# Publisher view

Change between views using the change view button in the lower right <img width="45" height="44" alt="grafik" src="https://github.com/user-attachments/assets/6c0c919d-cf19-4fbd-90b5-c5253778ea9d" />.
Change between GOOSE and SV using the <img width="53" height="53" alt="grafik" src="https://github.com/user-attachments/assets/c0e5b047-1c2f-40fa-b2e8-9f89bf2f712b" /> or <img width="34" height="35" alt="grafik" src="https://github.com/user-attachments/assets/d4babebf-9b2b-45d2-9f23-347802407e38" /> buttons.

<img width="1745" height="600" alt="grafik" src="https://github.com/user-attachments/assets/dd1e9e81-c7c7-4001-beb6-b076489c63b9" />


To subscribe:

. Click on a published FCDA in the left column
. Click on an External Reference in the right column, under the heading "Available to subscribe"
. When a subscription is done a supervision is automatically allocated unless this option is disabled (see <<Settings>>)
A small heart-beat icon image:supervision.png[width=25] is shown and details of the supervision are shown (also shown when hovering over the icon)
. On the right of each FCDA a number shows the total subscriptions to that FCDA within the file

To unsubscribe:

. Click on a published FCDA in the left column
. Click on an External Reference in the right column, under the heading "Subscribed"

## Invalid or Missing Subscriptions

Files may have missing or invalid subscriptions for a number of reasons.
- A missing subscription may be shown if the SCL file is only a partial representation of the substation configuration (e.g. an icd or cid file)
- Some manufacturer’s use the ExtRef information for indicating internal information to the IED (e.g. SEL’s proprietary message quality mapping)

If a subscription is missing in the open file, a yellow triangle with an exclamation mark is shown. If a subscription is invalid an exclamation mark will be shown inside a red circle.


## Filtering

Published data can be filtered by one or more of:

* Subscribed
* Not Subscribed
* Data Objects
* Quality

It can be convenient to filter by "Not Subscribed" while carrying out mappings, as items will be removed from the list once they are subscribed.

If using add-on plugins to provide manufacturer-specific functionality, it can be convenient to filter out quality where it will automatically be mapped for the user.

> TIP: It is recommended only to filter out quality and rely on an additional plugin as part of an engineering process where it is known that quality will be mapped correctly.



Subscribed data can be filtered by _Unspecified service types_. 
Both GOOSE and SV traffic when configured have a `serviceType` or `pServT` attribute which specified GOOSE or SV traffic. It is an optional field and can be missing.
For some devices it may be useful to ignore traffic without a service type.

* _Non-matching preconfigured_.
Where preconfigured types are used, any types which don't match are hidden when this option is enabled instead of being shown as disabled.

## Sorting



Within the publishing view, published data can be sorted by:
- Data Model - the order of the file
- Object Reference - the full path of the object within the SCL file
- Full Description - the concatenated descriptions (based on the desc attribute) of Logical Device, Logical Node, Data Object and Data Attribute description
- Data Object and Data Attribute
- Data Attribute

Subscribed data can be sorted by:
- _Data model_ - the order of the file
- _Internal address_ - the `intAddr` of each External Reference
- _Description_ - the `desc` attribute of each External Reference

## Settings

The following setting options can be selected by clicking on the settings button <img width="31" height="32" alt="grafik" src="https://github.com/user-attachments/assets/3086e12b-3548-4a46-9e5b-e3180949fdd4" />.

- _Change Supervision LNs_. This option is on by default. If turned off, supervisions will not be allocated as subscriptions are mapped.
> NOTE: For some manufacturers (notably, GE) this may result in subscriptions not being fully configured/functional
- _Allow External Plugins_ - This option is on by default.
- _Check Only Preconfigured Service and Basic Types_. This option is _off_ by default. When on, the CDC (common data class) checks for IEC 61850-6 Ed 2.1 are not carried out and mapping is allowed between incompatible CDCs.
This would be required, for instance when mapping a trip signal (LN `PTRC` and CDC `ACT` on the published data) to an input (with CDC `SPS` in preconfigured attributes on an External Reference).
- _Read-only view_. In this view, the user may click on published or subscribed data without risk of creating or removing a mapping.
The highlight color changes and a small padlock <img width="31" height="36" alt="grafik" src="https://github.com/user-attachments/assets/015cf9b8-d729-4dce-8138-7350f1171334" /> is shown near the top of the left hand column.

## Datatype information

By hovering over a published item, the common data class and the basic type are displayed.
> TIP: These can only be shown for external references unless preferred attributes are configured.
