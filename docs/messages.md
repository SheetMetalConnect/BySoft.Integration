# Messages

QuotationFactory shows these messages with the checked part. `MessageLanguage` chooses English (`En`) or Dutch (`Nl`).

## Verdict

| Level | Meaning |
|---|---|
| ❌ Error | The part is refused. One error is enough |
| ⚠️ Warning | Shown with the part, does not refuse it. `WarningsAsErrors` can turn chosen warnings into errors |
| ✅ Information | The part passed, or BySoft gave a remark without a level |

BySoft must answer with `Ok` or `WarningFound` for a part to pass. A missing or unknown answer refuses it.

## Before and after

The part names and ids are examples.

| Part | Before | After |
|---|---|---|
| Bracket-01, bending gives an error (example text) | *Nothing shown* | ❌ BySoft cannot calculate the bending of this part: 'Unable to create the bending sequence'. Change the part or its settings in BySoft CAM and check again. |
| Bracket-01, bending gives a warning | *Nothing shown* | ⚠️ BySoft has a remark about the bending of this part: 'Unable to create the bending sequence'. Check this in BySoft CAM. |
| Plate-02, short flange | Violations of minimum side length. Status: ErrorFound | ❌ A flange is too short to bend. Make the flange longer or choose other tools. (BySoft: Violations of minimum side length) |
| Plate-02, hole near a bend | Contours in entry zone. Status: WarningFound | ⚠️ A hole or cutout is too close to a bend. Move it away from the bend line. (BySoft: Contours in entry zone) |
| Housing-03, material not in the workbook | Error. Material mapping not found in data/MaterialMapping.xlsx for material-id: steel-x. | ❌ Material 'steel-x' is not linked to a BySoft material. Add it to MaterialMapping.xlsx and check again. |
| Housing-03, machine not in the workbook | Error. Machine could not be found in data/MachineMapping.xlsx. for machine-id: machine-x. | ❌ Machine 'machine-x' is not linked to a BySoft machine. Add it to MachineMapping.xlsx and check again. |
| Cover-04, gateway answers 503 | Error. BySoft checkPart failed: *text of the gateway* | ❌ BySoft cannot be reached. Check that the BySoft CAM API is running and check again. |
| Cover-04, gateway answers 504 | Error. BySoft checkPart failed: *text of the gateway* | ❌ BySoft gave no answer in time (CheckPart). Check whether BySoft is busy and check again. |
| Cover-04, good part | *No message* | ✅ BySoft check OK: part Cover-04 can be made. |

A 502 gives the same message as a 503.

## Labels of BySoft

Each message ends with the label as BySoft gave it. A label that is not in this list is quoted: *BySoft reports 'label' for the bending. Check this in BySoft CAM.*

| BySoft label | English | Dutch |
|---|---|---|
| Contours present<br>*Contouren aanwezig* | The contours of the part are not right. Check the outline of the drawing. | De contouren van het onderdeel kloppen niet. Controleer de omtrek in de tekening. |
| Outside contours<br>*Uitwendige contouren* | The outside contour is not right. Check that the drawing has exactly one closed outline. | De buitencontour klopt niet. Controleer of de tekening precies één gesloten omtrek heeft. |
| Texts lie outside part<br>*Tekst buiten deel* | A text lies outside the part. Remove or move it in the drawing. | Er staat tekst buiten het onderdeel. Verwijder of verplaats die in de tekening. |
| Open contours<br>*Open contouren* | A contour is not closed. Close it in the drawing. | Een contour is niet gesloten. Sluit de contour in de tekening. |
| Contours shorter than X mm<br>*Contouren korter X mm* | A contour is very short. Check for loose line pieces in the drawing. | Een contour is erg kort. Controleer de tekening op losse lijnstukjes. |
| Short segmentation<br>*Korte segmentering* | A contour consists of many short pieces. Draw it with whole lines and arcs. | Een contour bestaat uit veel korte stukjes. Teken die met hele lijnen en bogen. |
| Overlapping contour(s)<br>*Overlappen contour(en)* | Contours overlap. Remove the double lines from the drawing. | Contouren overlappen elkaar. Verwijder de dubbele lijnen uit de tekening. |
| Contours/texts without cutting technology<br>*Contouren/teksten zonder snijtechnologie* | A contour or text has no cutting technology. Assign it in BySoft CAM. | Een contour of tekst heeft geen snijtechnologie. Wijs die toe in BySoft CAM. |
| Contours without tool correction<br>*Contouren zonder gereedschapscorrectie* | A contour has no tool correction. Set it in BySoft CAM. | Een contour heeft geen gereedschapscorrectie. Stel die in BySoft CAM in. |
| Contours without machining sequence or with same machining sequence<br>*Contouren zonder of met dezelfde bewerkingsvolgorde* | The cutting order of the contours is missing or not unique. Set the order in BySoft CAM. | De snijvolgorde van de contouren ontbreekt of is dubbel. Stel de volgorde in BySoft CAM in. |
| Lead-ins/lead-outs intersects contours<br>*Aan-/eindsnede snijden contouren* | A lead-in or lead-out crosses a contour. Move it in BySoft CAM. | Een aansnijding of uitloop kruist een contour. Verplaats die in BySoft CAM. |
| Reverse segment side for lead-ins/lead-outs<br>*Aan-/afsnijding segmentzijde invers* | A lead-in or lead-out is on the wrong side of the contour. Change the side in BySoft CAM. | Een aansnijding of uitloop zit aan de verkeerde kant van de contour. Wissel de kant in BySoft CAM. |
| Risk of collision<br>*Botsingsgevaar* | The cutting head can collide. Check the cutting order in BySoft CAM. | De snijkop kan botsen. Controleer de snijvolgorde in BySoft CAM. |
| Cutting parameter set<br>*Snijparameter ingesteld* | The cutting parameters need attention. Check material, thickness and cutting machine. | De snijparameters vragen aandacht. Controleer materiaal, dikte en snijmachine. |
| Bend lines that do not end on contour<br>*Niet op contour eindigende buiglijnen* | A bend line does not end on the contour. Extend the bend line to the edge of the part. | Een buiglijn eindigt niet op de contour. Trek de buiglijn door tot de rand van het onderdeel. |
| Overlapping bend zones<br>*Overlappende buigzones* | Two bends are too close to each other. Put them further apart. | Twee zettingen liggen te dicht bij elkaar. Zet ze verder uit elkaar. |
| Contours in entry zone<br>*Contouren in inloopzone* | A hole or cutout is too close to a bend. Move it away from the bend line. | Een gat of uitsparing zit te dicht bij een zetting. Zet die verder van de buiglijn. |
| Violations of minimum side length<br>*Inbreuk op de minimale beenlengte* | A flange is too short to bend. Make the flange longer or choose other tools. | Een flens is te kort om te zetten. Maak de flens langer of kies ander gereedschap. |
| Bending sequence<br>*Buigvolgorde* | BySoft finds no possible bending order. Change the bends or set the order in BySoft CAM. | BySoft vindt geen mogelijke zetvolgorde. Pas de zettingen aan of stel de volgorde in BySoft CAM in. |
| Tool setup plan<br>*Instellingsschema* | BySoft finds no tool setup for the bends. Choose the tools in BySoft CAM. | BySoft vindt geen gereedschapsopstelling voor de zettingen. Kies het gereedschap in BySoft CAM. |
| Backgauges<br>*Aanslagen* | The part cannot be put against the backgauges. Set the backgauges in BySoft CAM. | Het onderdeel kan niet tegen de aanslagen. Stel de aanslagen in BySoft CAM in. |
| Angle measurement system<br>*Hoekmeetsysteem* | The angle measurement does not fit this part. Check its settings in BySoft CAM. | De hoekmeting past niet bij dit onderdeel. Controleer de instelling in BySoft CAM. |
| Automatically calculated bend data<br>*Automatisch berekende buiggegevens* | BySoft cannot calculate the bend data. Check material, thickness, radius and bending machine. | BySoft kan de buiggegevens niet berekenen. Controleer materiaal, dikte, radius en kantbank. |
