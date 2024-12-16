  ```mermaid
classDiagram
direction LR
class struct_testrun_records {
  fk_p_testrun: bigint
  fk_uri_p_testrun: bigint
  c_custom_fields: jsonb
  fk_testcase: bigint
  fk_uri_testcase: bigint
  c_testcaserevision: text
  fk_defect: bigint
  fk_uri_defect: bigint
  c_result: text
  fk_executedby: bigint
  fk_uri_executedby: bigint
  c_executed: timestamp without time zone
  c_duration: real
  c_comment: text
  c_teststepresults: jsonb
  c_testparameters: jsonb
  c_iteration: integer
  c_signed: boolean
  }

  class testrun {
  c_pk: bigint
  c_uri: bigint
  c_rev: bigint
  c_deleted: boolean
  fk_author: bigint
  fk_uri_author: bigint
  c_created: timestamp without time zone
  fk_document: bigint
  fk_uri_document: bigint
  c_finishedon: timestamp without time zone
  c_groupid: text
  c_homepagecontent: text
  c_id: text
  c_idprefix: text
  c_istemplate: boolean
  c_keepinhistory: boolean
  c_location: text
  fk_project: bigint
  fk_uri_project: bigint
  c_query: text
  c_selecttestcasesby: text
  c_status: text
  fk_summarydefect: bigint
  fk_uri_summarydefect: bigint
  fk_template: bigint
  fk_uri_template: bigint
  c_title: text
  c_type: text
  c_updated: timestamp without time zone
  c_usereportfromtemplate: boolean
  }
testcase --> testrun
testcase --|> workitem
testrun <-- struct_testrun_records



```