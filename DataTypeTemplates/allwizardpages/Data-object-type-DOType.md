**Add DOType**

<img align="right" src="https://user-images.githubusercontent.com/66802940/133856906-5b1e5d93-4a0f-4d26-9ad6-fd8705026193.png" alt="alt text" width="200">

To create a new `DOType`, follow these steps:

1. Navigate to the list of `DOType`s in the **template editor**.
2. Click on the **Add DOType** button.
3. Select either a `DOType` from the template library or leave the **value** field empty.

*Settings*: 
1. **id***: Ensure that the ID is unique within the entire project. 
2. **desc**: Provide a user-defined description.

*From IEC 61850*

OpenSCD templates provide suggestions for all common data classes defined in the IEC&#8239;61850&#x2011;7&#x2011;3. However, unlike `EnumType`s, you will need to edit the imported `DOType` to suit your requirements.

> NOTE: `DOType`s in the OpenSCD templates often contain only a minimal `DOType` or `CDC`. In most cases, you will need to add more children to customize it for your needs. Refer to the `DOType` definition in the standard for guidance.


*User-defined* 

A blank `DOType` is added to the project, which in many cases is invalid, so do not stop here.

<img align="right" src="https://user-images.githubusercontent.com/66802940/133857438-05b4b1bc-b931-4fbd-a887-a25b03e06d64.png" alt="alt text" width="250">

&nbsp;

**Edit DOType**

1. Navigate to the list of `DOType`s in the **Template editor**.
2. Click on the `DOType` you want to edit.


&nbsp;


*Settings*:

1. **id***: Ensure that the id is unique in the entire project. 
2. **desc**: User-defined description field.
3. **cdc***: Common Data Class definition according to IEC 61850-7-3.
4. List of all child `DA` of `DO`. Each item shows the `id` and the type (`bType`). If the type starts with **#**, then the `DA` is either a constructed attribute or an enumeration. `SDO` attributes are always constructed data and reference a `DOType` itself.

&nbsp;


**Remove DOType**

1. Open the `DOType` you want to remove in the **Edit DOType** wizard.
2. Click on the **Remove** button.

> **WARNING**: OpenSCD does not perform validity checks before removal, so proceed with caution!

*Example*:
```
<DOType  cdc="DPC" id="myENC">
    <DA name="origin" bType="Enum" dchg="true" fc="ST" type="OpenSCD_Originator"/>
    <DA name="stVal" bType="Enum" dchg="true" fc="ST" type="BehaviourModeKind"/>
    <DA name="q" bType="Quality" qchg="true" fc="ST"/>
    <DA name="t" bType="Timestamp" fc="ST"/>
    <DA name="ctlModel" bType="Enum" fc="CF" type="CtlModelKind">
        <Val>sbo-with-enhanced-security</Val>
    </DA>
    <DA name="sboTimeout" bType="INT32U" fc="CF">
        <Val>30000</Val>
    </DA>
    <DA name="operTimeout" bType="INT32U" fc="CF">
        <Val>600</Val>
    </DA>
    <DA name="pulseConfig" bType="Struct" fc="CO" type="OpenSCD_PulseConfig"/>
    <DA name="SBOw" bType="Struct" fc="CO" type="OpenSCD_OpenSBOw"/>
    <DA name="Oper" bType="Struct" fc="CO" type="OpenSCD_OpenSBOw"/>
    <DA name="Cancel" bType="Struct" fc="CO" type="OpenSCD_Cancel"/>
</DOType>
```