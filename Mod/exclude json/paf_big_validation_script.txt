DROP TEMPORARY TABLE IF EXISTS validation_results;
CREATE TEMPORARY TABLE validation_results (
    table_name        VARCHAR(255),
    row_count         BIGINT,
    checksum		  BIGINT,
    chk_type		  VARCHAR(255),
    chk_cols		  VARCHAR(255)
);

-- prodstg_pe
-- >datacleanup
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'datacleanup' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.datacleanup
ORDER BY EVENT_ID DESC LIMIT 2000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(EVENT_ID, '#'),
				IFNULL(PROCESS_ID, '#'),
				IFNULL(CLEAN_UP, '#'),
				IFNULL(TARGET_APP, '#'),
				IFNULL(UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.datacleanup
ORDER BY EVENT_ID DESC LIMIT 2000
)
WHERE vr.table_name = 'datacleanup';


-- >act_hi_taskinst
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'act_hi_taskinst' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.act_hi_taskinst
ORDER BY ID_ DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(EXECUTION_ID_, '#'),
				IFNULL(ID_, '#'),
				IFNULL(PARENT_TASK_ID_, '#'),
				IFNULL(PROC_DEF_ID_, '#'),
				IFNULL(PROC_INST_ID_, '#'),
				IFNULL(TENANT_ID_, '#'),
				IFNULL(ASSIGNEE_, '#'),
				IFNULL(CATEGORY_, '#'),
				IFNULL(CLAIM_TIME_, '#'),
				IFNULL(DELETE_REASON_, '#'),
				IFNULL(DESCRIPTION_, '#'),
				IFNULL(DUE_DATE_, '#'),
				IFNULL(DURATION_, '#'),
				IFNULL(END_TIME_, '#'),
				IFNULL(FORM_KEY_, '#'),
				IFNULL(NAME_, '#'),
				IFNULL(OWNER_, '#'),
				IFNULL(PRIORITY_, '#'),
				IFNULL(START_TIME_, '#'),
				IFNULL(TASK_DEF_KEY_, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.act_hi_taskinst
ORDER BY ID_ DESC LIMIT 5000
)
WHERE vr.table_name = 'act_hi_taskinst';


-- >act_hi_procinst
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'act_hi_procinst' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.act_hi_procinst
ORDER BY ID_ DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(END_ACT_ID_, '#'),
				IFNULL(ID_, '#'),
				IFNULL(PROC_DEF_ID_, '#'),
				IFNULL(PROC_INST_ID_, '#'),
				IFNULL(START_ACT_ID_, '#'),
				IFNULL(START_USER_ID_, '#'),
				IFNULL(SUPER_PROCESS_INSTANCE_ID_, '#'),
				IFNULL(TENANT_ID_, '#'),
				IFNULL(BUSINESS_KEY_, '#'),
				IFNULL(DELETE_REASON_, '#'),
				IFNULL(DURATION_, '#'),
				IFNULL(END_TIME_, '#'),
				IFNULL(NAME_, '#'),
				IFNULL(START_TIME_, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.act_hi_procinst
ORDER BY ID_ DESC LIMIT 5000
)
WHERE vr.table_name = 'act_hi_procinst';


-- >act_hi_identitylink
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'act_hi_identitylink' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.act_hi_identitylink
ORDER BY ID_ DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(GROUP_ID_, '#'),
				IFNULL(ID_, '#'),
				IFNULL(PROC_INST_ID_, '#'),
				IFNULL(TASK_ID_, '#'),
				IFNULL(USER_ID_, '#'),
				IFNULL(TYPE_, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.act_hi_identitylink
ORDER BY ID_ DESC LIMIT 5000
)
WHERE vr.table_name = 'act_hi_identitylink';


-- >act_hi_varinst
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'act_hi_varinst' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.act_hi_varinst
ORDER BY ID_ DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BYTEARRAY_ID_, '#'),
				IFNULL(EXECUTION_ID_, '#'),
				IFNULL(ID_, '#'),
				IFNULL(PROC_INST_ID_, '#'),
				IFNULL(TASK_ID_, '#'),
				IFNULL(CREATE_TIME_, '#'),
				IFNULL(DOUBLE_, '#'),
				IFNULL(LAST_UPDATED_TIME_, '#'),
				IFNULL(LONG_, '#'),
				IFNULL(NAME_, '#'),
				IFNULL(REV_, '#'),
				IFNULL(TEXT2_, '#'),
				IFNULL(TEXT_, '#'),
				IFNULL(VAR_TYPE_, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.act_hi_varinst
ORDER BY ID_ DESC LIMIT 5000
)
WHERE vr.table_name = 'act_hi_varinst';


-- >act_hi_actinst
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'act_hi_actinst' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.act_hi_actinst
ORDER BY ID_ DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(ACT_ID_, '#'),
				IFNULL(CALL_PROC_INST_ID_, '#'),
				IFNULL(EXECUTION_ID_, '#'),
				IFNULL(ID_, '#'),
				IFNULL(PROC_DEF_ID_, '#'),
				IFNULL(PROC_INST_ID_, '#'),
				IFNULL(TASK_ID_, '#'),
				IFNULL(TENANT_ID_, '#'),
				IFNULL(ACT_NAME_, '#'),
				IFNULL(ACT_TYPE_, '#'),
				IFNULL(ASSIGNEE_, '#'),
				IFNULL(DELETE_REASON_, '#'),
				IFNULL(DURATION_, '#'),
				IFNULL(END_TIME_, '#'),
				IFNULL(START_TIME_, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.act_hi_actinst
ORDER BY ID_ DESC LIMIT 5000
)
WHERE vr.table_name = 'act_hi_actinst';


-- >paf_doc_sign_sender_refine_bus_process
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_doc_sign_sender_refine_bus_process' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_doc_sign_sender_refine_bus_process
ORDER BY ID_ DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(PROCESS_ID, '#'),
				IFNULL(ACTIVE_FLAG, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(NEW_SENDER_ADVISOR_NUMBER, '#'),
				IFNULL(NEW_SENDER_NAME, '#'),
				IFNULL(UPDATED_BY, '#'),
				IFNULL(UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_doc_sign_sender_refine_bus_process
ORDER BY ID_ DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_doc_sign_sender_refine_bus_process';


-- >act_ru_execution
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'act_ru_execution' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.act_ru_execution
ORDER BY ID_ DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(ACT_ID_, '#'),
				IFNULL(ID_, '#'),
				IFNULL(ID_LINK_COUNT_, '#'),
				IFNULL(PARENT_ID_, '#'),
				IFNULL(PROC_DEF_ID_, '#'),
				IFNULL(PROC_INST_ID_, '#'),
				IFNULL(ROOT_PROC_INST_ID_, '#'),
				IFNULL(START_USER_ID_, '#'),
				IFNULL(TENANT_ID_, '#'),
				IFNULL(BUSINESS_KEY_, '#'),
				IFNULL(CACHED_ENT_STATE_, '#'),
				IFNULL(DEADLETTER_JOB_COUNT_, '#'),
				IFNULL(EVT_SUBSCR_COUNT_, '#'),
				IFNULL(IS_ACTIVE_, '#'),
				IFNULL(IS_CONCURRENT_, '#'),
				IFNULL(IS_COUNT_ENABLED_, '#'),
				IFNULL(IS_EVENT_SCOPE_, '#'),
				IFNULL(IS_MI_ROOT_, '#'),
				IFNULL(IS_SCOPE_, '#'),
				IFNULL(JOB_COUNT_, '#'),
				IFNULL(LOCK_TIME_, '#'),
				IFNULL(NAME_, '#'),
				IFNULL(REV_, '#'),
				IFNULL(START_TIME_, '#'),
				IFNULL(SUPER_EXEC_, '#'),
				IFNULL(SUSP_JOB_COUNT_, '#'),
				IFNULL(SUSPENSION_STATE_, '#'),
				IFNULL(TASK_COUNT_, '#'),
				IFNULL(TIMER_JOB_COUNT_, '#'),
				IFNULL(VAR_COUNT_, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.act_ru_execution
ORDER BY ID_ DESC LIMIT 5000
)
WHERE vr.table_name = 'act_ru_execution';


-- >act_ge_bytearray
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'act_ge_bytearray' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.act_ge_bytearray
ORDER BY ID_ DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(DEPLOYMENT_ID_, '#'),
				IFNULL(ID_, '#'),
				IFNULL(BYTES_, '#'),
				IFNULL(GENERATED_, '#'),
				IFNULL(NAME_, '#'),
				IFNULL(REV_, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.act_ge_bytearray
ORDER BY ID_ DESC LIMIT 5000
)
WHERE vr.table_name = 'act_ge_bytearray';


-- >act_ru_variable
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'act_ru_variable' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.act_ru_variable
ORDER BY ID_ DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BYTEARRAY_ID_, '#'),
				IFNULL(EXECUTION_ID_, '#'),
				IFNULL(ID_, '#'),
				IFNULL(PROC_INST_ID_, '#'),
				IFNULL(TASK_ID_, '#'),
				IFNULL(DOUBLE_, '#'),
				IFNULL(LONG_, '#'),
				IFNULL(NAME_, '#'),
				IFNULL(REV_, '#'),
				IFNULL(TEXT2_, '#'),
				IFNULL(TEXT_, '#'),
				IFNULL(TYPE_, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.act_ru_variable
ORDER BY ID_ DESC LIMIT 5000
)
WHERE vr.table_name = 'act_ru_variable';


-- >paf_audit
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_audit' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_audit
ORDER BY AUDIT_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(AUDIT_ID, '#'),
				IFNULL(EVENT_HDLR_CASE_ID, '#'),
				IFNULL(INTERNAL_REF_ID, '#'),
				IFNULL(PROCESS_ID, '#'),
				IFNULL(TASK_ID, '#'),
				IFNULL(ACTIONER, '#'),
				IFNULL(AUDIENCE_TYPE, '#'),
				IFNULL(COMMENTS, '#'),
				IFNULL(CONTEXT_PATH_AND_ARGS_INSTANCE, '#'),
				IFNULL(DEFAULT_EVENT_NAME, '#'),
				IFNULL(ENTRY_TYPE, '#'),
				IFNULL(EVENT_TYPE, '#'),
				IFNULL(EXTRA_EVENT_DATA, '#'),
				IFNULL(INTERNAL_REF_DEFAULT_NAME, '#'),
				IFNULL(INTERNAL_REF_TYPE, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(OCCUR_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_audit
ORDER BY AUDIT_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_audit';


-- >paf_bpm_msg_queue
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bpm_msg_queue' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_bpm_msg_queue
ORDER BY MSG_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(MSG_ID, '#'),
				IFNULL(MSG_SRC_PROCESS_ID, '#'),
				IFNULL(MSG_SRC_TASK_ID, '#'),
				IFNULL(MSG_TGT_BPM_NODE_ID, '#'),
				IFNULL(MSG_TGT_PROCESS_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(MSG_CONTENT, '#'),
				IFNULL(MSG_STATUS, '#'),
				IFNULL(MSG_TGT_PROCESS_DEF_CODE, '#'),
				IFNULL(MSG_TGT_PROCESS_INST_SEL_KEY, '#'),
				IFNULL(MSG_TGT_PROCESS_INST_SEL_VAL, '#'),
				IFNULL(MSG_TGT_PROCESS_WAIT_FLAG_KEY, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bpm_msg_queue
ORDER BY MSG_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bpm_msg_queue';


-- >paf_bus_data_history
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_data_history' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    '! BUS_DATA' as chk_cols
FROM prodstg_pe.paf_bus_data_history
ORDER BY BUS_DATA_HISTORY_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_DATA_HISTORY_ID, '#'),
				IFNULL(BUS_PROCESS_ID, '#'),
-- 				IFNULL(BUS_DATA, '#'),
				IFNULL(BUS_DATA_VERSION, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_data_history
ORDER BY BUS_DATA_HISTORY_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_data_history';


-- >paf_bus_index_data
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_index_data' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    '! INDEX_DATA' as chk_cols
FROM prodstg_pe.paf_bus_index_data
ORDER BY INDEX_DATA_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(BUS_TASK_ID, '#'),
				IFNULL(INDEX_DATA_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
-- 				IFNULL(INDEX_DATA, '#'),
				IFNULL(INDEX_DATA_SCHEMA, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(PROCESS_TYPE, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_index_data
ORDER BY INDEX_DATA_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_index_data';


-- >paf_bus_index_field
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_index_field' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_bus_index_field
ORDER BY FIELD_INDEX_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(BUS_TASK_ID, '#'),
				IFNULL(FIELD_INDEX_ID, '#'),
				IFNULL(COL_CODE, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(DATE_VAL, '#'),
				IFNULL(DECIMAL_VAL, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(NUM_VAL, '#'),
				IFNULL(PATH_INDEX, '#'),
				IFNULL(STR_VAL, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_index_field
ORDER BY FIELD_INDEX_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_index_field';


-- >paf_bus_model_migrated_data
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_model_migrated_data' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_bus_model_migrated_data
ORDER BY DATA_ID DESC LIMIT 2000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(DATA_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(FROM_VRRSION, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(RESULT, '#'),
				IFNULL(TO_VRRSION, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_model_migrated_data
ORDER BY DATA_ID DESC LIMIT 2000
)
WHERE vr.table_name = 'paf_bus_model_migrated_data';


-- >paf_bus_model_migrated_field
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_model_migrated_field' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    '! NEW_DATA,OLD_DATA' as chk_cols
FROM prodstg_pe.paf_bus_model_migrated_field
ORDER BY FIELD_ID DESC LIMIT 2000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(DATA_ID, '#'),
				IFNULL(FIELD_ID, '#'),
				IFNULL(ACTION_CODE, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
-- 				IFNULL(NEW_DATA, '#'),
				IFNULL(NEW_PATH, '#'),
-- 				IFNULL(OLD_DATA, '#'),
				IFNULL(OLD_PATH, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_model_migrated_field
ORDER BY FIELD_ID DESC LIMIT 2000
)
WHERE vr.table_name = 'paf_bus_model_migrated_field';


-- >paf_bus_process
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_process' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    '! BUS_DATA' as chk_cols
FROM prodstg_pe.paf_bus_process
ORDER BY BUS_PROCESS_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_DATA_INIT_CIFBPID, '#'),
				IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(LOCKED_USER_ID, '#'),
				IFNULL(PARENT_BUS_PROCESS_ID, '#'),
				IFNULL(REQUESTOR_SOURCE_ID, '#'),
				IFNULL(REQUESTOR_USER_ID, '#'),
				IFNULL(RUNTIME_EXT_RFTTRACKINGID, '#'),
				IFNULL(VENDOR_PROCESS_ID, '#'),
				IFNULL(APP_CODE, '#'),
				IFNULL(AT_RISK_PRIORITY, '#'),
				IFNULL(AT_RISK_TS, '#'),
-- 				IFNULL(BUS_DATA, '#'),
				IFNULL(BUS_DATA_ACCOUNT_NUMBER, '#'),
				IFNULL(BUS_DATA_CUSTOMER_NAME, '#'),
				IFNULL(BUS_DATA_VERSION, '#'),
				IFNULL(BUS_PROCESS_DEF_CODE, '#'),
				IFNULL(BUS_PROCESS_VERSION, '#'),
				IFNULL(COMPLETED_TS, '#'),
				IFNULL(COMPLETED_USER, '#'),
				IFNULL(COMPLETION_RESULT_CODE, '#'),
				IFNULL(DEADLINE_PRIORITY, '#'),
				IFNULL(DEADLINE_TS, '#'),
				IFNULL(INITIAL_PRIORITY, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(LOCKED_TS, '#'),
				IFNULL(PRIORITY, '#'),
				IFNULL(PROCESS_INITIATE_REASON, '#'),
				IFNULL(PROCESS_LANG, '#'),
				IFNULL(PROCESS_STAGE, '#'),
				IFNULL(PROCESS_SUBTYPE_CODE, '#'),
				IFNULL(PROCESS_TYPE_CODE, '#'),
				IFNULL(REQUESTOR_LOB, '#'),
				IFNULL(REQUESTOR_REGION, '#'),
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_process
ORDER BY BUS_PROCESS_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_process';


-- >paf_bus_process_rela
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_process_rela' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_bus_process_rela
ORDER BY BUS_PROCESS_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(RELA_BUS_PROCESS_ID, '#'),
				IFNULL(ACTIVE_FLAG, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(RELA_DESC, '#'),
				IFNULL(RELA_TYPE_NAME, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_process_rela
ORDER BY BUS_PROCESS_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_process_rela';


-- >paf_bus_process_stage_hist
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_process_stage_hist' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_bus_process_stage_hist
ORDER BY PROCESS_STAGE_HIST_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(PROCESS_STAGE_HIST_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(PROCESS_STAGE, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_process_stage_hist
ORDER BY PROCESS_STAGE_HIST_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_process_stage_hist';


-- >paf_bus_process_status_hist
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_process_status_hist' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_bus_process_status_hist
ORDER BY STATUS_HIST_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(STATUS_HIST_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(STATUS_CODE, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_process_status_hist
ORDER BY STATUS_HIST_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_process_status_hist';


-- >paf_bus_process_task_stat
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_process_task_stat' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_bus_process_task_stat
ORDER BY STAT_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(IDS, '#'),
				IFNULL(STAT_ID, '#'),
				IFNULL(APP_CODE, '#'),
				IFNULL(COUNT, '#'),
				IFNULL(EXECUTED_TS, '#'),
				IFNULL(FORMAT_DATE_DESC, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(ORG_CODE, '#'),
				IFNULL(PROCESS_DEF_CODE, '#'),
				IFNULL(RESULT_CODE, '#'),
				IFNULL(STAT_DATA, '#'),
				IFNULL(STAT_DATE, '#'),
				IFNULL(STAT_TYPE, '#'),
				IFNULL(STAT_URI, '#'),
				IFNULL(STATUS, '#'),
				IFNULL(STEP_TASK_DEF_CODE, '#'),
				IFNULL(SUBTYPE, '#'),
				IFNULL(TAG, '#'),
				IFNULL(TYPE, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_process_task_stat
ORDER BY STAT_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_process_task_stat';


-- >paf_bus_task
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_task' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_bus_task
ORDER BY BUS_TASK_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(BUS_TASK_ID, '#'),
				IFNULL(LOCKED_USER_ID, '#'),
				IFNULL(ORC_PROCESS_RELA_ID, '#'),
				IFNULL(VENDOR_TASK_ID, '#'),
				IFNULL(AT_RISK_PRIORITY, '#'),
				IFNULL(AT_RISK_TS, '#'),
				IFNULL(BPM_PROCESS_DEF_CODE, '#'),
				IFNULL(BPM_TASK_STEP_DEF_CODE, '#'),
				IFNULL(BUS_DATA, '#'),
				IFNULL(COMPLETED_TS, '#'),
				IFNULL(COMPLETED_USER, '#'),
				IFNULL(COMPLETION_ACTION_CODE, '#'),
				IFNULL(COMPLETION_RESULT_CODE, '#'),
				IFNULL(CONTEXT_PATH, '#'),
				IFNULL(DEADLINE_PRIORITY, '#'),
				IFNULL(DEADLINE_TS, '#'),
				IFNULL(INITIAL_PRIORITY, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(LOCK_TYPE_CODE, '#'),
				IFNULL(LOCKED_TS, '#'),
				IFNULL(NEXT_WAKEUP_TS, '#'),
				IFNULL(PRIORITY, '#'),
				IFNULL(RUNTIME_EXT, '#'),
				IFNULL(RUNTIME_EXT_STP_FLAG, '#'),
				IFNULL(STARTED_TS, '#'),
				IFNULL(STATUS_CODE, '#'),
				IFNULL(TASK_NAME, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_task
ORDER BY BUS_TASK_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_task';


-- >paf_bus_task_assign
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_task_assign' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_bus_task_assign
ORDER BY ASSIGNMENT_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(ASSIGNMENT_ID, '#'),
				IFNULL(BUS_TASK_ID, '#'),
				IFNULL(ACTIVE_FLAG, '#'),
				IFNULL(ASSIGNED_REASON, '#'),
				IFNULL(ASSIGNED_TS, '#'),
				IFNULL(ASSIGNEE, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(UNASSIGNED_REASON, '#'),
				IFNULL(UNASSIGNED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_task_assign
ORDER BY ASSIGNMENT_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_task_assign';


-- >paf_bus_task_lock_hist
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_task_lock_hist' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_bus_task_lock_hist
ORDER BY BUS_TASK_LOCK_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_TASK_ID, '#'),
				IFNULL(BUS_TASK_LOCK_ID, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(LOCK_TYPE_CODE, '#'),
				IFNULL(LOCKED_BY, '#'),
				IFNULL(LOCKED_TS, '#'),
				IFNULL(UNLOCK_TYPE_CODE, '#'),
				IFNULL(UNLOCKED_BY, '#'),
				IFNULL(UNLOCKED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_task_lock_hist
ORDER BY BUS_TASK_LOCK_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_task_lock_hist';


-- >paf_bus_task_sleep_hist
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_bus_task_sleep_hist' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_bus_task_sleep_hist
ORDER BY BUS_TASK_SLEEP_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_TASK_ID, '#'),
				IFNULL(BUS_TASK_SLEEP_ID, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(SLEEP_END_TS, '#'),
				IFNULL(SLEEP_END_TYPE_CODE, '#'),
				IFNULL(SLEEP_ENDED_BY, '#'),
				IFNULL(SLEEP_INITIATED_BY, '#'),
				IFNULL(SLEEP_TS, '#'),
				IFNULL(SLEEP_TYPE_CODE, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_bus_task_sleep_hist
ORDER BY BUS_TASK_SLEEP_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_bus_task_sleep_hist';


-- >paf_doc
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_doc' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_doc
ORDER BY DOC_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BATCH_ID, '#'),
				IFNULL(DOC_ID, '#'),
				IFNULL(EXTERNAL_ID, '#'),
				IFNULL(ROOT_DOC_ID, '#'),
				IFNULL(ACTIVE_FLAG, '#'),
				IFNULL(CHECKSUM, '#'),
				IFNULL(CONTENT_LENGTH, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(DOC_ATTRS, '#'),
				IFNULL(DOC_CLASS, '#'),
				IFNULL(DOC_FORMAT_TYPE, '#'),
				IFNULL(DOC_NAME, '#'),
				IFNULL(DOC_OWNER, '#'),
				IFNULL(DOC_PATH, '#'),
				IFNULL(DOC_STATUS, '#'),
				IFNULL(DOC_TYPE, '#'),
				IFNULL(DOC_VERSION, '#'),
				IFNULL(EXTERNAL_APP, '#'),
				IFNULL(EXTERNAL_PATH, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(SOURCE_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_doc
ORDER BY DOC_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_doc';


-- >paf_doc_bundle_signer
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_doc_bundle_signer' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_doc_bundle_signer
ORDER BY BUNDLE_SIGNER_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUNDLE_ID, '#'),
				IFNULL(BUNDLE_SIGNER_ID, '#'),
				IFNULL(ACTIVE_FLAG, '#'),
				IFNULL(BUNDLE_SIGNER_STATUS, '#'),
				IFNULL(CELL_PHONE, '#'),
				IFNULL(CHOSEN_SIGN_METHOD, '#'),
				IFNULL(CHOSEN_SUB_SIGN_METHOD, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(DECLINED_REASON, '#'),
				IFNULL(ELIGIBLE_SUB_SIGN_METHOD, '#'),
				IFNULL(ELIGIBLE_SUB_SIGN_METHOD_DECLINED_REASON_CODE, '#'),
				IFNULL(ELIGIBLE_SUB_SIGN_METHOD_DECLINED_REASON_DESC, '#'),
				IFNULL(ELIGIBLE_SUB_SIGN_METHOD_DECLINED_REASON_LANG, '#'),
				IFNULL(EMAIL_BODY, '#'),
				IFNULL(EMAIL_SUBJECT, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(REFINED_CELL_PHONE, '#'),
				IFNULL(REFINED_SIGNER_EMAIL, '#'),
				IFNULL(REFINED_SIGNER_NAME, '#'),
				IFNULL(SIGN_REQUEST_SCHEDULED_TIME, '#'),
				IFNULL(SIGN_REQUEST_SCHEDULED_TIME_ZONE, '#'),
				IFNULL(SIGNER_EMAIL, '#'),
				IFNULL(SIGNER_KEY, '#'),
				IFNULL(SIGNER_NAME, '#'),
				IFNULL(SUB_SIGN_METHOD_SIGNER_KEY, '#'),
				IFNULL(UPDATED_BY, '#'),
				IFNULL(UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_doc_bundle_signer
ORDER BY BUNDLE_SIGNER_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_doc_bundle_signer';


-- >paf_doc_process_rela
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_doc_process_rela' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_doc_process_rela
ORDER BY RELA_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(DOC_ID, '#'),
				IFNULL(PROCESS_ID, '#'),
				IFNULL(RELA_ID, '#'),
				IFNULL(TASK_ID, '#'),
				IFNULL(ACTIVE_FLAG, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(ORDER_KEY, '#'),
				IFNULL(RELA_TYPE, '#'),
				IFNULL(SUB_RELA_TYPE, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_doc_process_rela
ORDER BY RELA_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_doc_process_rela';


-- >paf_doc_signer_refine
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_doc_signer_refine' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_doc_signer_refine
ORDER BY BUS_PROCESS_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(ACTIVE_FLAG, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(NEW_CELL_PHONE, '#'),
				IFNULL(NEW_CHOSEN_SIGN_METHOD, '#'),
				IFNULL(NEW_CHOSEN_SUB_SIGN_METHOD, '#'),
				IFNULL(NEW_ELIGIBLE_SUB_SIGN_METHOD, '#'),
				IFNULL(NEW_ELIGIBLE_SUB_SIGN_METHOD_DECLINED_REASON_CODE, '#'),
				IFNULL(NEW_ELIGIBLE_SUB_SIGN_METHOD_DECLINED_REASON_DESC, '#'),
				IFNULL(NEW_ELIGIBLE_SUB_SIGN_METHOD_DECLINED_REASON_LANG, '#'),
				IFNULL(NEW_EMAIL, '#'),
				IFNULL(NEW_EMAIL_BODY, '#'),
				IFNULL(NEW_EMAIL_SUBJECT, '#'),
				IFNULL(NEW_NAME, '#'),
				IFNULL(NEW_SIGN_REQUEST_SCHEDULED_TIME, '#'),
				IFNULL(NEW_SIGN_REQUEST_SCHEDULED_TIME_ZONE, '#'),
				IFNULL(NEW_SUB_SIGN_METHOD_SIGNER_KEY, '#'),
				IFNULL(SIGNER_KEY, '#'),
				IFNULL(UPDATED_BY, '#'),
				IFNULL(UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_doc_signer_refine
ORDER BY BUS_PROCESS_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_doc_signer_refine';


-- >paf_doc_status_hist
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_doc_status_hist' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_doc_status_hist
ORDER BY STATUS_HIST_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(BUS_TASK_ID, '#'),
				IFNULL(DOC_ID, '#'),
				IFNULL(STATUS_HIST_ID, '#'),
				IFNULL(USER_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(DOC_CLASS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(STATUS, '#'),
				IFNULL(STATUS_REASON, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_doc_status_hist
ORDER BY STATUS_HIST_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_doc_status_hist';


-- >paf_doc_tmplt_bundle
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_doc_tmplt_bundle' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_doc_tmplt_bundle
ORDER BY BUNDLE_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUNDLE_CORRELATION_ID, '#'),
				IFNULL(BUNDLE_ID, '#'),
				IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(ACTIVE_FLAG, '#'),
				IFNULL(BUNDLE_STATUS, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(ELIGIBLE_SUB_SIGN_METHOD, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(REFINED_SENDER_ADVISOR_NUMBER, '#'),
				IFNULL(REFINED_SENDER_NAME, '#'),
				IFNULL(SENT_DATE, '#'),
				IFNULL(SIGN_METHOD, '#'),
				IFNULL(SIGN_REQUEST_SCHEDULED_TIME, '#'),
				IFNULL(SIGN_REQUEST_SCHEDULED_TIME_ZONE, '#'),
				IFNULL(UPDATED_BY, '#'),
				IFNULL(UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_doc_tmplt_bundle
ORDER BY BUNDLE_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_doc_tmplt_bundle';


-- >paf_doc_tmplt_inst
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_doc_tmplt_inst' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_doc_tmplt_inst
ORDER BY DOC_TMPLT_INST_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUNDLE_REQ_ID, '#'),
				IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(BUS_TASK_ID, '#'),
				IFNULL(DOC_ID, '#'),
				IFNULL(DOC_TMPLT_INST_ID, '#'),
				IFNULL(REQ_INST_ID, '#'),
				IFNULL(ROOTMODEL_ID, '#'),
				IFNULL(ROOTMODEL_REF_ID, '#'),
				IFNULL(SIGNED_DOC_ID, '#'),
				IFNULL(ACTIVE_FLAG, '#'),
				IFNULL(ADDITIONAL_DETAILS, '#'),
				IFNULL(ALLOW_IN_SESSION_SIGN_FLAG, '#'),
				IFNULL(ALLOW_REMOTE_SIGN_FLAG, '#'),
				IFNULL(ALLOW_WET_SIGN_FLAG, '#'),
				IFNULL(CHOSEN_SIGN_METHOD, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(DOC_TMPLT_DEF_CODE, '#'),
				IFNULL(DOC_TMPLT_PROCESS_REL_DEF_CODE, '#'),
				IFNULL(DOC_TMPLT_REQ_REL_DEF_CODE, '#'),
				IFNULL(LANG, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(OWNER_KEY, '#'),
				IFNULL(STATUS, '#'),
				IFNULL(STATUS_REASON, '#'),
				IFNULL(STATUS_UPDATED_TS, '#'),
				IFNULL(VERSION_NUM, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_doc_tmplt_inst
ORDER BY DOC_TMPLT_INST_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_doc_tmplt_inst';


-- >paf_doc_tmplt_inst_recipient
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_doc_tmplt_inst_recipient' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_doc_tmplt_inst_recipient
ORDER BY DOC_TMPLT_INST_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(DOC_TMPLT_INST_ID, '#'),
				IFNULL(CELL_PHONE, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(RECIPIENT_EMAIL, '#'),
				IFNULL(RECIPIENT_KEY, '#'),
				IFNULL(RECIPIENT_NAME, '#'),
				IFNULL(SIG_DEF_CODE, '#'),
				IFNULL(UPDATED_BY, '#'),
				IFNULL(UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_doc_tmplt_inst_recipient
ORDER BY DOC_TMPLT_INST_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_doc_tmplt_inst_recipient';


-- >paf_doc_tmplt_inst_reqlet
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_doc_tmplt_inst_reqlet' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_doc_tmplt_inst_reqlet
ORDER BY DOC_TMPLT_INST_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(CHILD_PROCESS_ID, '#'),
				IFNULL(DOC_TMPLT_INST_ID, '#'),
				IFNULL(PARENT_PROCESS_ID, '#'),
				IFNULL(REQUESTLET_ID, '#'),
				IFNULL(REQUESTLET_REF_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_doc_tmplt_inst_reqlet
ORDER BY DOC_TMPLT_INST_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_doc_tmplt_inst_reqlet';


-- >paf_doc_tmplt_inst_role
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_doc_tmplt_inst_role' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_doc_tmplt_inst_role
ORDER BY DOC_TMPLT_INST_ROLE_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(DOC_TMPLT_DEF_ROLE_ID, '#'),
				IFNULL(DOC_TMPLT_INST_ID, '#'),
				IFNULL(DOC_TMPLT_INST_ROLE_ID, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(LEVEL, '#'),
				IFNULL(ROLE, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_doc_tmplt_inst_role
ORDER BY DOC_TMPLT_INST_ROLE_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_doc_tmplt_inst_role';


-- >paf_external_event
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_external_event' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_external_event
ORDER BY EVENT_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(EVENT_ID, '#'),
				IFNULL(PROCESS_ID, '#'),
				IFNULL(SOURCE_ID, '#'),
				IFNULL(SOURCE_USER_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(EVENT_ATTRS, '#'),
				IFNULL(EVENT_CHANNEL, '#'),
				IFNULL(EVENT_DIRECTION, '#'),
				IFNULL(EVENT_PAYLOAD, '#'),
				IFNULL(EVENT_SUBTYPE, '#'),
				IFNULL(EVENT_TYPE, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(SOURCE_APP, '#'),
				IFNULL(SOURCE_LANG, '#'),
				IFNULL(SOURCE_LOB, '#'),
				IFNULL(SOURCE_REASON, '#'),
				IFNULL(SOURCE_REGION, '#'),
				IFNULL(SOURCE_TS, '#'),
				IFNULL(TARGET_APP, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_external_event
ORDER BY EVENT_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_external_event';


-- >paf_external_event_map
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_external_event_map' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_external_event_map
ORDER BY my_row_id DESC LIMIT 2000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(EXTERNAL_ID, '#'),
				IFNULL(PROCESS_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(EXTERNAL_TYPE, '#'),
				IFNULL(LAST_UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_external_event_map
ORDER BY my_row_id DESC LIMIT 2000
)
WHERE vr.table_name = 'paf_external_event_map';


-- >paf_external_event_resp
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_external_event_resp' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_external_event_resp
ORDER BY EVENT_RESP_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(CORRELATED_EVENT_ID, '#'),
				IFNULL(EVENT_RESP_ID, '#'),
				IFNULL(PROCESS_ID, '#'),
				IFNULL(ATTRS, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(PAYLOAD, '#'),
				IFNULL(SEQ_NUMBER, '#'),
				IFNULL(SOURCE_APP, '#'),
				IFNULL(STATUS, '#'),
				IFNULL(STATUS_DETAIL, '#'),
				IFNULL(TARGET_APP, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_external_event_resp
ORDER BY EVENT_RESP_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_external_event_resp';


-- >paf_job_status
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_job_status' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_job_status
ORDER BY BATCH_JOB_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BATCH_JOB_ID, '#'),
				IFNULL(EXECUTING_INSTANCE, '#'),
				IFNULL(FINISHED_TS, '#'),
				IFNULL(JOB_NAME, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(LOCKED_TO, '#'),
				IFNULL(LOG_MSG, '#'),
				IFNULL(STARTED_TS, '#'),
				IFNULL(STATUS, '#'),
				IFNULL(UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_job_status
ORDER BY BATCH_JOB_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_job_status';


-- >paf_ref_table_item_prop
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_ref_table_item_prop' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_ref_table_item_prop
ORDER BY REF_ITEM_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(REF_ITEM_ID, '#'),
				IFNULL(REF_TABLE_ID, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(PROP_NAME, '#'),
				IFNULL(PROP_VALUE, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_ref_table_item_prop
ORDER BY REF_ITEM_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_ref_table_item_prop';


-- >paf_req_inst
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_req_inst' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_req_inst
ORDER BY REQ_INST_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(REQ_INST_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(REQ_DATA, '#'),
				IFNULL(REQ_DEF_CODE, '#'),
				IFNULL(REQ_TYPE_JSON, '#'),
				IFNULL(UPDATED_BY, '#'),
				IFNULL(UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_req_inst
ORDER BY REQ_INST_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_req_inst';


-- >paf_req_inst_process_rela
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_req_inst_process_rela' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_req_inst_process_rela
ORDER BY REQ_INST_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(REQ_INST_ID, '#'),
				IFNULL(ACTIVE_FLAG, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(PATH, '#'),
				IFNULL(UPDATED_BY, '#'),
				IFNULL(UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_req_inst_process_rela
ORDER BY REQ_INST_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_req_inst_process_rela';


-- >paf_task_check_item
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_task_check_item' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_task_check_item
ORDER BY BUS_PROCESS_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(BUS_TASK_ID, '#'),
				IFNULL(ITEM_ID, '#'),
				IFNULL(AUTO_CHECKED_RESULT, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_BY, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(MANUAL_CHECKED, '#'),
				IFNULL(VISIBLE_RESULT, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_task_check_item
ORDER BY BUS_PROCESS_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_task_check_item';


-- >paf_task_follow_up_hist
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_task_follow_up_hist' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_task_follow_up_hist
ORDER BY HIST_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(BUS_TASK_ID, '#'),
				IFNULL(HIST_ID, '#'),
				IFNULL(ITEM_ID, '#'),
				IFNULL(ADDITIONAL_DETAILS, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(SLEEP_DURATION, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_task_follow_up_hist
ORDER BY HIST_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_task_follow_up_hist';


-- >paf_task_follow_up_item
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'paf_task_follow_up_item' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    'all' as chk_cols
FROM prodstg_pe.paf_task_follow_up_item
ORDER BY BUS_PROCESS_ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(BUS_PROCESS_ID, '#'),
				IFNULL(BUS_TASK_ID, '#'),
				IFNULL(ITEM_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
				IFNULL(LAST_UPDATED_BY, '#'),
				IFNULL(LAST_UPDATED_TS, '#'),
				IFNULL(VISIBLE_RESULT, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.paf_task_follow_up_item
ORDER BY BUS_PROCESS_ID DESC LIMIT 5000
)
WHERE vr.table_name = 'paf_task_follow_up_item';


-- >pe_process_storage
INSERT INTO validation_results (table_name, row_count,chk_type,chk_cols)
SELECT
    'pe_process_storage' AS table_name,
    COUNT(*) AS row_count,
    'partial' as chk_type,
    '! DATA' as chk_cols
FROM prodstg_pe.pe_process_storage
ORDER BY ID DESC LIMIT 5000;
 
UPDATE validation_results vr
SET checksum = (
SELECT
    SUM(
        CRC32(
            CONCAT_WS('|',
                IFNULL(ID, '#'),
				IFNULL(PARENT_ID, '#'),
				IFNULL(CREATED_BY, '#'),
				IFNULL(CREATED_TS, '#'),
-- 				IFNULL(DATA, '#'),
				IFNULL(LAST_UPDATED_TS, '#')
            )
        )
    ) AS checksum
FROM prodstg_pe.pe_process_storage
ORDER BY ID DESC LIMIT 5000
)
WHERE vr.table_name = 'pe_process_storage';

select * from validation_results;


