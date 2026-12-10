---
title: MDG - integration in the workflow
excerpt: Synchronous check function for business partners
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## Running a Compliance Check from an SAP MDG Workflow

For SAP Master Data Governance (SAP MDG) integrations, use class /AEB/CL_CMP_PB_SYNC_CHK_BC to run a compliance check on a business partner from within a workflow.

Configure the workflow to perform these actions in order:

1. Save the business partner using the data from the change request.
2. Run the business partner compliance check using /AEB/CL_CMP_PB_SYNC_CHK_BC. Note: The business partner must already be saved when the check runs because it reads the saved data directly from the business partner tables.&#x20;
3. If the check returns a critical result, the workflow must wait for compliance result handling to complete. (until the result-handling BAdI is called, see next step)&#x20;
4. &#x20;The call to the result-handling BAdI signals that the workflow can resume.&#x20;
5. Now the workflow replicates the business partner to the target systems.

Example implementation:

```text Call the check and handle the result
PARAMETERS: bu_prt TYPE bu_partner.
PARAMETERS: chg_req TYPE /aeb/cl_cmp_pb_sync_chk_bc=>t_mdg_chg_req_no. "MDG Change Request number"

DATA:
  result      TYPE REF TO /aeb/if_cmp_pb_chk_res_do,
  chk_res_dos TYPE /aeb/if_cmp_pb_ou_chk_res_do=>tt_ou_chk_res_do,
  chk_res_do  TYPE REF TO /aeb/if_cmp_pb_ou_chk_res_do,
  sync_chk_bc TYPE REF TO /aeb/cl_cmp_pb_sync_chk_bc,
  exc         TYPE REF TO /aeb/cx_01_abs_sc,
  parm_exc    TYPE REF TO /aeb/cx_01_pb_missing_parm_sc.

sync_chk_bc = /aeb/cl_cmp_pb_sync_chk_bc=>new( ).
TRY.
    result = sync_chk_bc->check_business_partner( im_partner_number = bu_prt
                                         im_mdg_chg_req_no = chg_req  ).

    WRITE result->get_result_as_string( ).

    /aeb/cl_01_msgbox=>information( im_msg_txt = result->get_result_as_string( ) ).

    chk_res_dos = result->get_ou_chk_res_dos( ).  "each org unit has it's own result
    IF chk_res_dos IS INITIAL. RETURN. ENDIF.
    chk_res_do = chk_res_dos[ 1 ].

    WRITE /.
    WRITE chk_res_do->has_critical( ).  "in this case the workflow has to be stopped
    WRITE /.
    WRITE chk_res_do->has_warning( ).
    WRITE /.
    WRITE chk_res_do->has_error( ). "in this case the workflow has to wait unit manually restart
    WRITE /.
    WRITE chk_res_do->get_org_unit( ).
    WRITE /.
    WRITE chk_res_do->get_status_id( ).
  CATCH  /aeb/cx_cmp_pb_sync_chk_sc INTO exc.
    CASE exc->textid.
      WHEN /aeb/cx_cmp_pb_sync_chk_sc=>cx_bo_not_existing.
"           do error handling
      WHEN  /aeb/cx_cmp_pb_sync_chk_sc=>cx_bo_not_lockable.
"           do error handling
    ENDCASE.
    WRITE exc->/aeb/if_01_cx_message~get_msg_as_str( ).
  CATCH /aeb/cx_01_pb_missing_parm_sc INTO parm_exc.
"           do error handling
    WRITE parm_exc->get_text( ).
ENDTRY.
```

## Handle result of the compliance check&#x20;

A business add-in (BAdI) is called to handle the result of every compliance check. If the check runs from an SAP MDG workflow, handling the result here is not necessary.&#x20;

But if the workflow pauses because of a critical result, the business partner is subsequently released in the Compliance Monitor. Use the following BAdIs to handle the release result:

* /AEB/CMP_BUS_PRT_02 (Suspicious partner found) - workflow still on hold&#x20;
* /AEB/CMP_BUS_PRT_03 (Nothing suspicious found) - workflow continues
* /AEB/CMP_BUS_PRT_07 (Suspicious partner was released) -workflow continues<br />

  All BAdIs above have these parameters:
* im_entry_mo, which could be used to change the mdg_chg_req_no
* im_check_context, which could be used to indentify where you called from (Monitor, SyncCheck ....)
* im_ous_chk_res_do, the check results of all org units, which could be used to compare different results

```text Implementation of /AEB/CMP_BUS_PRT_07 & /AEB/CMP_BUS_PRT_03
IF im_check_context->get_check_context( ) <> im_check_context->c_chk_context_sync "Sync context is set if called from workflow
     and NOT im_entry_mo->get_mdg_chg_req_no( ) is initial.
*     call the workflow and release it 
*     if release was possible, clear the chg req no
      im_entry_mo->set_mdg_chg_req_no( ). "clear MDG chg req no, if object is not more suspicious
ENDIF.
```

```text Implementation of /AEB/CMP_BUS_PRT_02
if im_entry_mo->get_status_id( ) = 'J'. "Status forbidden, this was a real match
* 	complete the workflow
		im_entry_mo->set_mdg_chg_req_no( ).
endif.
```

<br />

If an error occurs, your IT team must investigate the cause. The user must then manually restart the current workflow so that the business partner check runs again.

<br />