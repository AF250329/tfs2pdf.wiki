If you building this application on your machine: just clone repository, build and run it from folder where `\templates` folder exist. <br/>
If you need to send it to someone just zip together executable and `\templates` folder

Open any shell (for example Powershell) and run executable with parameters.

`tfs2pdf.exe --token=<your TFS token> <TFS item ID>`

for example:

`tfs2pdf.exe --token=yx4pcq7a3erlwrbxxxosio4az7aoatxqa2qs65fub  318371`

The PDF file will be generated with the same name as work item ID.
