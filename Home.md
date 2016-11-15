#!/bin/bash

function createHTML() {
OUTPUTFILE="/tmp/printerList.html"

if [ -s "$OUTPUTFILE" ]
then
    rm "$OUTPUTFILE"
fi
echo "<html><head>" >> "$OUTPUTFILE"
echo "<style>" >> "$OUTPUTFILE"
echo "img.ssicon {" >> "$OUTPUTFILE"
echo "	display: block;" >> "$OUTPUTFILE"
echo "	margin: auto;" >> "$OUTPUTFILE"
echo "	height:60px;" >> "$OUTPUTFILE"
echo "	width:60px;" >> "$OUTPUTFILE"
echo "}" >> "$OUTPUTFILE"
echo "h3 {" >> "$OUTPUTFILE"
echo "	text-align:center;" >> "$OUTPUTFILE"
echo "}" >> "$OUTPUTFILE"
echo "div {" >> "$OUTPUTFILE"
echo "    width:240px;" >> "$OUTPUTFILE"
echo "    display: inline-block" >> "$OUTPUTFILE"
echo "}" >> "$OUTPUTFILE"
echo "section {" >> "$OUTPUTFILE"
echo "	margin-top:30px;" >> "$OUTPUTFILE"
echo "    margin-left:130px;" >> "$OUTPUTFILE"
echo "    width: 180px;" >> "$OUTPUTFILE"
echo "    float: right;" >> "$OUTPUTFILE"
echo "    position: absolute;" >> "$OUTPUTFILE"
echo "}" >> "$OUTPUTFILE"
echo "img.form {" >> "$OUTPUTFILE"
echo "	float: left;" >> "$OUTPUTFILE"
echo "	width: 60px;" >> "$OUTPUTFILE"
echo "	height: 60px;" >> "$OUTPUTFILE"
echo "	margin-left:20px;" >> "$OUTPUTFILE"
echo "	margin-top: 10px;" >> "$OUTPUTFILE"
echo "}" >> "$OUTPUTFILE"
echo "</style>" >> "$OUTPUTFILE"
echo "</head>" >> "$OUTPUTFILE"
echo "<body>" >> "$OUTPUTFILE"
echo "<img class="ssicon" src=\"./images/selfservice.png\">" >> "$OUTPUTFILE"
echo "<h3>Select which printers to install</h3>" >> "$OUTPUTFILE"
echo "<form>" >> "$OUTPUTFILE"
echo "<div>" >> "$OUTPUTFILE"
echo "  <img class="form" src="./images/ricoh.png">" >> "$OUTPUTFILE"
echo "  <section><input type=\"checkbox\" name=\"printer\" value=\"Ricoh-Global\" checked=\"checked\">Ricoh-Global Queue</section>" >> "$OUTPUTFILE"
echo "</div>" >> "$OUTPUTFILE"
echo "<div>" >> "$OUTPUTFILE"
echo "  <img class="form" src="./images/hp3630.png">" >> "$OUTPUTFILE"
echo "  <section><input type=\"checkbox\" name=\"printer\" value=\"HP3630\" checked=\"checked\">HP DeskJet 3630</section>" >> "$OUTPUTFILE"
echo "</div>" >> "$OUTPUTFILE"
echo "<div>" >> "$OUTPUTFILE"
echo "  <img class=\"form\" src=\"./images/hpc6100.png\">" >> "$OUTPUTFILE"
echo "  <section><input type=\"checkbox\" name=\"printer\" value=\"HPC6100\" checked=\"checked\">HP Photosmart C6100</section>" >> "$OUTPUTFILE"
echo "</div>" >> "$OUTPUTFILE"
echo "</form>" >> "$OUTPUTFILE"
echo "</body>" >> "$OUTPUTFILE"
echo "</html>" >> "$OUTPUTFILE"
}

createHTML
chosenPrinters=$(/usr/local/Mash.app/Contents/MacOS/Mash -f "/tmp/printerList.html" -h 380 -b1F "Install")
if [[ ${#chosenPrinters[@]} > 0 ]]
then 
    for printer in "${chosenPrinters[@]}"
    do
        trigger=$(echo "$printer" | sed 's/printer=//g')
        
        jamf policy -trigger "$trigger"
        
    done
fi
exit 0