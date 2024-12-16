<img width=80 src="https://www.ptse.nl/ptse-logo.png" align="right">
# Enumerations
<details markdown='1'>
<summary>Enumeration definitions</summary>

```mermaid
classDiagram
class ```analyticsConsents``` {
<<enumeration>>
```accepted```
```declined```
}
class ```approval_status``` {
<<enumeration>>
```waiting```
```approved```
```disapproved```
}
class ```build_wi_link_role``` {
<<enumeration>>
}
class ```commentTags``` {
<<enumeration>>
```approvals```
```secure```
```signatures```
}
class ```documents.document_status``` {
<<enumeration>>
```draft```
```active```
```obsolete```
}
class ```documents.document_type``` {
<<enumeration>>
```productSpecification```
```testSpecification```
```generic```
}
class ```feature_link_type``` {
<<enumeration>>
```excluded```
```included```
```implicitly-included```
}
class ```hyperlink_role``` {
<<enumeration>>
```ref_int```
```ref_ext```
}
class ```platform``` {
<<enumeration>>
```windows```
```linux```
```osx```
```other```
}
class ```priority``` {
<<enumeration>>
```90.0```
```70.0```
```50.0```
```30.0```
```10.0```
}
class ```resolution``` {
<<enumeration>>
```done```
```wontdo```
```duplicate```
```incomplete```
```cannotreproduce```
```invalid```
```later```
}
class ```result``` {
<<enumeration>>
```passed```
```failed```
```blocked```
}
class ```script_type``` {
<<enumeration>>
```condition```
```function```
```saveHook```
}
class ```status``` {
<<enumeration>>
```open```
```inprogress```
```reopened```
```done```
```verified```
```rejected```
}
class ```testing.test_result``` {
<<enumeration>>
```passed```
```failed```
```blocked```
}
class ```testrun_selectTestCasesBy``` {
<<enumeration>>
```manualSelection```
```staticQueryResult```
```dynamicQueryResult```
```staticLiveDoc```
```dynamicLiveDoc```
```automatedProcess```
}
class ```variationType``` {
<<enumeration>>
```mandFeature```
```optFeature```
```orFeature```
```altFeature```
}
class ```workitem_link_role``` {
<<enumeration>>
```parent```
```implements```
```depends_on```
```duplicates```
```follow_up```
```verifies```
```specifies```
```triggered_by```
```uses```
```affects```
```tracks```
```derived_from```
```branched_from```
```relates_to```
}
class ```workitem_type``` {
<<enumeration>>
```userstory```
```requirement```
```epic```
```task```
```testcase```
```issue```
```changerequest```
```release```
}
```
</details>
<img width=80 src="https://www.ptse.nl/ptse-logo.png" align="right">
# Module Definitions
<details markdown='1'>
<summary>Module type definitions</summary>

```mermaid
classDiagram
class ```Product Specification``` {
id
Version
}
```Module``` <|-- ```Product Specification```
class ```Test Specification``` {
id
Version
}
```Module``` <|-- ```Test Specification```
class ```Generic``` {
id
Version
}
```Module``` <|-- ```Generic```
```
</details>
<img width=80 src="https://www.ptse.nl/ptse-logo.png" align="right">
# WorkItem types
<details markdown='1'>
<summary>Workitem type definitions</summary>

```mermaid
classDiagram
class ```User Story``` {
id
Estimate in Story Points
}
```WorkItem``` <|-- ```User Story```
class ```Requirement``` {
id
Target Version
Requirement Type
}
```WorkItem``` <|-- ```Requirement```
class ```Epic``` {
id
Epic Estimate
Target Version
Child Story Points
}
```WorkItem``` <|-- ```Epic```
class ```Task``` {
id
}
```WorkItem``` <|-- ```Task```
class ```Test Case``` {
id
Test Type
Test Case ID
Test Steps
}
```WorkItem``` <|-- ```Test Case```
class ```Issue``` {
id
Occurred in Version
Target Version
}
```WorkItem``` <|-- ```Issue```
class ```Change Request``` {
id
}
```WorkItem``` <|-- ```Change Request```
class ```Release``` {
id
Release Plan
Build ID
Public Launch
Feature Freeze Date
Code Freeze Date
Release PM
Release QA
QA Assessment
Release Test Evidence
Build
}
```WorkItem``` <|-- ```Release```
```
</details>
<img width=80 src="https://www.ptse.nl/ptse-logo.png" align="right">
# WorkItem Link roles
<details markdown='1'>
<summary>Workitem relations</summary>

```mermaid
classDiagram
```User Story``` --> ```Requirement``` : ```implements```
```Task``` --> ```User Story``` : ```implements```
```Issue``` --> ```User Story``` : ```implements```
```User Story``` --> ```User Story``` : ```depends_on```
```User Story``` --> ```Requirement``` : ```depends_on```
```User Story``` --> ```Epic``` : ```depends_on```
```User Story``` --> ```Task``` : ```depends_on```
```User Story``` --> ```Test Case``` : ```depends_on```
```User Story``` --> ```Issue``` : ```depends_on```
```User Story``` --> ```Change Request``` : ```depends_on```
```User Story``` --> ```Release``` : ```depends_on```
```Epic``` --> ```User Story``` : ```depends_on```
```Epic``` --> ```Epic``` : ```depends_on```
```Issue``` --> ```Task``` : ```depends_on```
```Issue``` --> ```Issue``` : ```depends_on```
```Change Request``` --> ```User Story``` : ```depends_on```
```Change Request``` --> ```Change Request``` : ```depends_on```
```User Story``` --> ```User Story``` : ```duplicates```
```Requirement``` --> ```Requirement``` : ```duplicates```
```Epic``` --> ```Epic``` : ```duplicates```
```Task``` --> ```Task``` : ```duplicates```
```Test Case``` --> ```Test Case``` : ```duplicates```
```Issue``` --> ```Issue``` : ```duplicates```
```Change Request``` --> ```Change Request``` : ```duplicates```
```Release``` --> ```Release``` : ```duplicates```
```User Story``` --> ```User Story``` : ```follow_up```
```User Story``` --> ```Change Request``` : ```follow_up```
```Epic``` --> ```Epic``` : ```follow_up```
```Task``` --> ```User Story``` : ```follow_up```
```Task``` --> ```Task``` : ```follow_up```
```Task``` --> ```Test Case``` : ```follow_up```
```Task``` --> ```Issue``` : ```follow_up```
```Issue``` --> ```User Story``` : ```follow_up```
```Issue``` --> ```Task``` : ```follow_up```
```Issue``` --> ```Issue``` : ```follow_up```
```Change Request``` --> ```User Story``` : ```follow_up```
```Test Case``` --> ```User Story``` : ```verifies```
```Test Case``` --> ```Requirement``` : ```verifies```
```Test Case``` --> ```Issue``` : ```verifies```
```Requirement``` --> ```User Story``` : ```specifies```
```Requirement``` --> ```Change Request``` : ```specifies```
```Issue``` --> ```Test Case``` : ```triggered_by```
```Release``` --> ```Release``` : ```uses```
```Issue``` --> ```Requirement``` : ```affects```
```Issue``` --> ```Release``` : ```affects```
```Change Request``` --> ```Requirement``` : ```tracks```
```Change Request``` --> ```Release``` : ```tracks```
```
</details>