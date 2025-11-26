**Create GSEControl element**

The publisher plugin maintained in the OpenSCD organization and part of many distributions is the best tools to do this job. In the OpenSCD distribution, you can find this editor plugin under the name `Publisher`.
To create a `GSEControl` element, navigate to the `GOOSE` radio button (left upper corner) to open the GSEControl editor. Here you can see on the left hand side all existing GOOSE control blocks in the file, sorted by the IEDs. You can filter to find the GSEControl as well as IED or other elements that are on the path of the report. 

Next to the inactive IED list item, you can see the `Add GSEContro` button. When you click on it, a new report control is created, with a dummy name and without any user content.

<img width="1338" height="573" alt="grafik" src="https://github.com/user-attachments/assets/be9b969e-2f1e-4b6a-8213-3f13e26c119a" />

From there on, you can edit the GSEControl control in the same way is with an existing report control element as described here [edit report](https://github.com/com-pas/compas-open-scd/wiki/Edit-GOOSE-Control-Blocks)

**Add data set:**

<img align="right" width="28" height="29" alt="grafik" src="https://github.com/user-attachments/assets/57011180-8ff8-441f-ba59-d31630d2e059" />

A new GOOSE is not linked to any data set, yet (`datSet` is not existing). You can add a new data set to the GOOSE in the data set pane 
Similar to a new GSEControl element, the data set with minimum information is added, and you can then manipulate the data set as described [Edit Data Set](https://github.com/com-pas/compas-open-scd/wiki/Craete-Data-Set).

