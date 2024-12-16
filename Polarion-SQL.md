<img width=80 src="https://www.ptse.nl/ptse-logo.png" align="right">

# Introduction
<details markdown='1'>
<summary>Welcome to this Polarion SQL webinar.</summary>

## Welcome 
Organised by Professional in Tools for Systems Engineering (PTSE) 
  - owner Henk Broeze (INCOSE ESEP & OMG UML/SysML certified) 
  - provides specialized systems engineering tool services:
    - Requirements Management (Polarion/DOORS) tools;
    - UML tools.
  - directly or via business partners like Mithun Training
  - broeze@ptse.nl

## Objective of this webinar:  
  - Introduction to SQL 
  - **How** and **Where** to apply SQL to Polarion and use in Polarion queries.

## Logistics: 
  - Recording / share material?  
  - Duration max 1 hr: 45 min presentation followed by Q&A on posted Teams questions;  
  - Microphones are expected to be muted;

## Warning: 
- Using psql on the Polarion server can break your Polarion service when applying SQL updates. 
- SQL update commands, i.e. CREATE/UPDATE/DROP, are beyond the scope of this webinar.
 </details>
 
<img style="float:right;" width=80 src="https://www.ptse.nl/ptse-logo.png" align="right">
  
# 1. SQL basics
<details markdown='1'>
<summary>Introduction to the Standardized Query and data manipulation Language for Relational databases.</summary>

## Relational database
A relational database consists of interrelated tables,

## Example database
 ```mermaid
 classDiagram
 class countries {
 continent
country
}
 class codes {
 code
country
}
codes-->countries
```

## SQL Syntax
   SELECT \<clause\>  
   FROM \<tables\>  
   WHERE \<conditions\>  
   
## Sample Queries
|level|need|SQL|
|----|----|----|
|Filter on columns|All continemts in countries|SELECT continent FROM countries;|
|Filter on special  olumn value|All countries in Europe|SELCT country <br/> FROM countries <br/>WHERE continent = 'Europe';|
|Combine tables|All codes from Europe|SELECT code<br/> FROM countries, codes <br/> WHERE  countries.country =  codes.country;|

**Live DEMO**
</details>

<img style="float:right;" width=80 src="https://www.ptse.nl/ptse-logo.png" align="right">

# 2. Intro SQL in Polarion
<details markdown='1'><summary>In Polarion the basic query technology is Lucent but can be extendedor replaced by SQL queries. </summary>

## Polarion data storage
- Subversion (svn) stores Polarion data in XML format
- Postgres database for storing the Polarion index for fast query-ing
- Workspace for caching dedicated files

<img src="https://wiki.postgresql.org/images/3/30/PostgreSQL_logo.3colors.120x120.png">Postgress database</img>

## Apply basic SQL queries to Polarion

SQL Syntax  
   SELECT \<clause\>  
   FROM \<tables\>  

### One table
 |function|Query|
 |----|----|
|All projects|SELECT C_ID FROM project;|
|All workitem identifiers|SELECT C_ID FROM workitem;|
|All workitem information |SELECT * FROM workitem;|

**Live DEMO**
*  Postgress database, the Polarion index database  
    psql -U polarion -p 5433.

### SQL Syntax Advanced
   SELECT \<clause\>  
   FROM \<tables\>  
   WHERE \<conditions\> 

### conditioned
 |function|Query|
 |----|----|
|All workitem of a certain type|SELECT workitem.c_id FROM workitem, project WHERE workitem.C_TYPE = 'testcase';|

 

## A Polarion tables subset
```mermaid
classDiagram
direction RL
class project { 
   C_PK  
   C_ID 
}  
class module {  
  C_PK  
  C_ID  
  FK_PROJECT  
  C_MODULELOCATION
   C_MODULENAME  
}
class workitem {  
  C_PK  
  C_ID  
  FK_PROJECT 
  FK_MODULE
}   
class cf_workitem {
  C_NAME
  C_STRING_VALUE  
  FK_WORKITEM
}
class struct_linked_workitems {
 FK_P_WORKITEM
 FK_URI_P_WORKITEM 
 C_ROLE 
 F FK_WORKITEM
 FK_URI_WORKITEM
 C_REVISION
 C_SUSPECT
}
 module-->project
 workitem-->project
 cf_workitem-->workitem
 workitem-->module
  struct_linked_workitems --> workitem
  workitem --> struct_linked_workitems 
```
### Polarion Relational database implementation:
- Tables refer to other tables with foreign (FK) key fields pointing to the master table primary key;
- In Polarion the primary key (column) is the C_PK column, if there is any;
- Foreign key columns are prefixed by FK_ and in general a format of: FK_<referenced table>.

### combining tables
 |function|Query|
 |----|----|
|All workitem identifiers in a particular project|SELECT workitem.c_id FROM workitem, project WHERE workitem.FK_PROJECT = project.C_PK AND  project.C_ID = 'elibrary';|
|All testcases linked to a particular requirement|STRUCT_WORKITEM_LINKEDWORKITEMS link WHERE link.FK_URI_P_WORKITEM = q.C_URI;|

## Polarion full database model
<a href="https://testdrive.polarion.com/polarion/sdk/index.html" target="_blank">SDK documentation</a>

[[https://bettersoftwarecode.files.wordpress.com/2020/06/image-30.png]]

## Test management subset example
```mermaid
classDiagram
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
struct_testrun_records --> testrun
testrun-->workitem : testcase
```
</details>

<img style="float:right;" width=80 src="https://www.ptse.nl/ptse-logo.png" align="right">

# 3. Where can SQL be used in Polarion
<details markdown='1'><summary>SQL can be used to advance querying in several Polarion functions</summary>

## SQL application
SQL can be used wherever Lucene can be used:
- Tracker
- Global search?
- Widgets
- API

## Lucene vs SQL
|Characteristic|Lucene|SQL|
|----|----|----|
|Application|Traker, global search, widgets, wiki macro, API|Traker, global search, widgets, wiki macro, API|
|Number of levels/tables|One level with fields and document.id and project.id added to workitem|Any depth|
|Scope|Find workitems and modules/pages|
|Additional functions|
|Ease of use|Simple and guided|Complex and unguided|
|
- In velocity scripting for example, assume we have #set($sqlQuery = SELECT * from WORKITEM where WORKITEM.C_TYPE='requirement')
  - <a href="https://testdrive.polarion.com/polarion/sdk/doc/javadoc/com/polarion/alm/tracker/[ITrackerService](https://testdrive.polarion.com/polarion/sdk/doc/javadoc/com/polarion/alm/tracker/ITrackerService.html#queryWorkItems(java.lang.String,java.lang.String).html#queryWorkItems(java.lang.String,java.lang.String)">queryWorkitems</a>("type:requirement AND **SQL:**($sqlQuery","id")
  - <a href="https://testdrive.polarion.com/polarion/sdk/doc/javadoc/com/polarion/platform/persistence/[IDataService](https://testdrive.polarion.com/polarion/sdk/doc/javadoc/com/polarion/platform/persistence/IDataService.html#sqlSearch(java.lang.String)).html#sqlSearch(java.lang.String)">sqlSearch</a>($sqlQuery)
  - <a href="https://testdrive.polarion.com/polarion/sdk/doc/javadoc/com/polarion/platform/persistence/[IDataService](https://testdrive.polarion.com/polarion/sdk/doc/javadoc/com/polarion/platform/persistence/IDataService.html#searchInstances(java.lang.String,java.lang.String,java.lang.String)).html#searchInstances(java.lang.String,java.lang.String,java.lang.String)">searchInstances</a>("Workitems", SQL:($sqlQuery),"id")

(Note: Be aware of scope issue which means SQL is applied to whole database instead of current project only (Security applies though) so project refinement is necessary)
 
</details>
<img  width=80 src="https://www.ptse.nl/ptse-logo.png" align="right">

# 4. Advanced SQL functions
 <details markdown='1'><summary>SQL has an extended set of functions for making sophisticated queries</summary>

## Frequently used functions

 |function|Meaning|example|
 |----|----|----|
 |COUNT|number of|SELECT COUNT(*) FROM countries;|
 |IN|value in a set|SELECT * FROM countries WHERE continent IN ('Europe', 'Asia');|
|LIKE|expression|SELECT continent FROM countries WHERE continent LIKE '%America%';|
|DISTINCT|Unique values|SELECT distinct(continent) FROM countries WHERE continent LIKE '%America%';|

**Polarion SQL example**: 
- SELECT * <BR/>  FROM WORKITEM WHERE description LIKE '%shall%'
- SELECT * FROM WORKITEM WHERE C_STATUS IN ('open', 'draft')

**LIVE DEMO**

Postgress SQL documentation see: [[https://www.postgresql.org/docs/current/functions.html]]

</details>

<img width=80 src="https://www.ptse.nl/ptse-logo.png" align="right">

# 5. Applying math logic
<details markdown='1'><summary>Mathematic logic rulesapply to sophisticated comditions</summary>

## Applicable to SQL conditions
SQL Syntax  
   SELECT \<clause\>  
   FROM \<tables\>  
   WHERE **\<conditions\>**

## Examples:

|Symbol|Graph|Math|Meaning|SQL example|
|----|----|----|----|----|
|Disjunction|<img width=100  src="https://upload.wikimedia.org/wikipedia/commons/3/30/Venn0111.svg"/>|A $\vee$ B|A OR B| WORKITEM.C_STATUS = 'open' OR <BR>WORKITEM.C_STATUS = 'progress'|
|Conjunction|<img width=100  src="https://upload.wikimedia.org/wikipedia/commons/9/99/Venn0001.svg"/>|A $\wedge$ B|A AND B|WORKITEM.C_TYPE= 'requirement' AND<BR> WORKITEM.C_STATUS = 'progress' |
|Negation|<img width=100 src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Aminb.png"/>|$\neg$|A AND NOT B |WORKITEM.C_TYPE= 'requirement' AND <BR>NOT WORKITEM.C_STATUS = 'progress'  |

Note: 
- Polarion traker is based on conjunction (AND). 
- Use parenthesis to group logical conditions

**LIVE Demo** 
|Conjunction|inversed|
|----|----|
|WORKITEM.C_STATUS = 'open' OR <BR>WORKITEM.C_STATUS = 'progress' | NOT (WORKITEM.C_STATUS = 'open' OR <BR>WORKITEM.C_STATUS = 'progress')|
|WORKITEM.C_STATUS = 'open' OR <BR>WORKITEM.C_STATUS = 'progress' | NOT WORKITEM.C_STATUS = 'open' AND <BR>NOT WORKITEM.C_STATUS = 'progress'|
</details>

<img width=80 src="https://www.ptse.nl/ptse-logo.png" align="right">

# Conclusions
<details markdown='1'><summary>Take away and next webinar</summary>
- Powerfull and fast way for sophisticated queries
- Not just query workitems
- Note: No debug options and weak sytax error messages in Polarion
- options for AI 

## Next PTSE webinar candidates:
- Polarion SQL advanced
- Specification of Polarion project configurations with UML
- Query Polarion with Python pandas, Rest API based

This webinar can be found hier: https://github.com/broeze/ptse/wiki/Polarion-SQL  
For questions or inquiries: broeze@ptse.nl
</details>

