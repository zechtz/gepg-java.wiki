This library exposes all possible requests and responses to and from GePG.

#### For Billing

**Requests**(`com.watabelabs.gepg.mappers.bill.requests`)

-   `GepgBillCanclReq`
-   `GepgBillControlNoReuse`
-   `GepgBillHdr`
-   `GepgBillItem`
-   `GepgBillSubReq`
-   `GepgBillTrxInf`

**Responses**(`com.watabelabs.gepg.mappers.bill.responses`)

-   `GepgBillCanclResp`
-   `GepgBillSubResp`

**Acks**(`com.watabelabs.gepg.mappers.bill.acks`)

-   `GepgBillSubReqAck`
-   `GepgBillSubResAck`
-   `GepgBillSubRespAck`

#### For Payments

**Requests**(`com.watabelabs.gepg.mappers.payment.requests`)

-   `GepgPmtSpInfo`
-   `GepgPymtTrxInf`

**Acks**(`com.watabelabs.gepg.mappers.payment.acks`)

-   `GepgOlPmtNtfSpInfoAck`
-   `GepgPmtSpInfoAck`

#### For Reconciliation

**Requests**(`com.watabelabs.gepg.mappers.reconciliation.requests`)

-   `GepgReconcBatchInfo`
-   `GepgReconcTrans`
-   `GepgReconcTrxInf`

**Responses**(`com.watabelabs.gepg.mappers.reconciliation.responses`)

-   `GepgSpReconcRespAck`

**Acks**(`com.watabelabs.gepg.mappers.reconciliation.acks`)

-   `GepgSpReconcResp`

All these DTOs conform to the GePG specification, eliminating the need to maintain your own DTOs.
