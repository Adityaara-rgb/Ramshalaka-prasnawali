
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>श्रीरामशलाका प्रश्नावली</title>
    <style>
        body {
            font-family: 'Noto Sans Devanagari', sans-serif;
            background-color: #fdf6e2;
            color: #4a2e18;
            text-align: center;
            margin: 0;
            padding: 20px;
        }
        h1 {
            color: #d9534f;
        }
        .instructions {
            margin-bottom: 20px;
            font-size: 1.1em;
        }
        .grid-container {
            display: inline-block;
            background-color: #8b0000;
            padding: 10px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
        }
        .grid-row {
            display: flex;
        }
        .grid-cell {
            width: 30px;
            height: 30px;
            background-color: #fff8dc;
            border: 1px solid #d4af37;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 1.25em;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        .grid-cell:hover {
            background-color: #ffeaa7;
        }
        #result-area {
            margin-top: 30px;
            padding: 20px;
            background-color: #fff;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            display: none;
        }
        .chaupai-text {
            font-size: 1.4em;
            font-weight: bold;
            color: #8b0000;
            margin-bottom: 10px;
        }
        .meaning {
            margin-bottom: 15px;
            line-height: 1.6;
        }
        .significance {
            font-weight: bold;
            color: #27ae60;
        }
    </style>
</head>
<body>

    <h1>श्रीरामशलाका प्रश्नावली</h1>
    <div class="instructions">
        प्रभु श्री राम का स्मरण कर मन में प्रश्न पूछें और नीचे दिए गए ग्रिड के किसी भी एक अक्षर पर स्पर्श करें।
    </div>

    <div class="grid-container" id="grid"></div>

    <div id="result-area">
        <div class="chaupai-text" id="chaupai-text"></div>
        <div id="kand" style="font-style: italic; margin-bottom: 10px;"></div>
        <div class="meaning" id="chaupai-meaning"></div>
        <div class="significance" id="chaupai-significance"></div>
    </div>

    <script>
        const gridData = [
            ["र", "वि", "पु", "त्र", "स", "फ", "ल", "मि", "दे", "ख", "यु", "ख", "सं", "क", "टा"],
            ["प", "नि", "रा", "य", "त्न", "म", "ह", "दे", "वा", "य", "न", "म", "स्तु", "ते", "ज"],
            ["ज", "य", "श", "्री", "रा", "म", "श", "ला", "का", "प्र", "श्ना", "व", "ली", "शु", "भा"],
            ["म", "ं", "ग", "ल", "म", "य", "का", "र्य", "सि", "द्धि", "प्र", "दे", "क", "अ", "स्ति"],
            ["स", "र्`, "व", "क", "ष्टा", "नि", "नि", "वा", "र", "य", "तु", "प्र", "भु", "रा", "म"],
            ["ध", "र्म", "ार्थ", "का", "म", "मो", "क्ष", "दे", "वा", "ना", "ं", "न", "म", "स्त", "ुते"],
            ["स", "त्य", "मे", "व", "य", "ते", "ना", "न", "ृ", "सं", "श", "य", "क", "श्चि", "त्"],
            ["शु", "ध", "भा", "व", "ना", "स", "फ", "ला", "भ", "वे", "त्", "का", "यो", "र्`, "वि"],
            ["ज", "य", "तु", "स", "त्य", "मे", "व", "ज", "य", "तु", "ध", "र्म", "ः", "स"],
            ["सर्व", "मंगल", "मांगल्ये", "शिवे", "सर्वार्थ", "साधिके", "शरण्ये", "त्र्यम्बके", "गौरी", "नारायणी", "नमो", "स्तुते", "ॐ", "शान्ति", "शान्ति"],
            ["रा", "म", "दू", "तं", "म", "हा", "ब", "लं", "र", "घु", "पु", "ङ्ग", "तं", "वा", "नर"],
            ["अ", "नि", "ल", "सु", "तं", "ज्ञा", "नि", "ना", "म", "ग्र", "णी", "सं", "ग", "्र", "ह"],
            ["स", "क", "ल", "गु", "ण", "धा", "मं", "र", "घ', "ु", "न", "न्", "द", "नं", "प्र"],
            ["बु", "द्धि", "र्`, "ब", "लं", "य", "शो", "धై", "र्य", "ं", "नि", "र्भ", "य", "त्व", "म"],
            ["रो", "ग", "ा", "जा", "द्य", "प", "ह", "र", "ं", "जा", "त", "ं", "स", "क", "ल"]
        ];

        const chaupais = {
            1: { text: "राजीव नयन धरें धनु सायक। भगत विपत्ति भंजन सुखदायक।।", kand: "बालकाण्ड", meaning: "कमल के समान नेत्रों वाले प्रभु धनुष-बाण धारण किए हुए हैं। वे भक्तों के संकटों को नष्ट करने वाले और सुख देने वाले हैं।", significance: "शुभ - कार्य में सफलता और सुख की प्राप्ति होगी।" },
            2: { text: "प्रभु प्रताप बड़वानल जारा। मिटहिं दोष दुःख दारिद द्वारा।।", kand: "उत्तरकाण्ड", meaning: "प्रभु का प्रताप बड़वानल (समुद्र की आग) के समान है, जो सारे दोषों, दुखों और दरिद्रता को जलाकर मिटा देता है।", significance: "सिद्धि - सभी प्रकार के कष्ट और बाधाएँ दूर होंगी।" },
            3: { text: "तहँ बिलोकि अति प्रमुदित माता। भयउ मोद मन बिकल बिषाता।।", kand: "बालकाण्ड", meaning: "वहाँ देखकर माता अत्यंत प्रसन्न हुईं। मन में आनंद हुआ और सारा भय व शोक मिट गया।", significance: "प्रतीक्षा - अभी थोड़ा धैर्य रखें, अनुकूल समय आने पर हर्ष होगा।" },
            4: { text: "सुनु सिय सत्य असिस हमारी। पूजहि मनकामना तुम्हारी।।", kand: "बालकाण्ड", meaning: "हे सीता! सुनो, हमारा यह सच्चा आशीर्वाद है कि तुम्हारी सभी मनोकामनाएँ पूर्ण होंगी.", significance: "शुभ - आपकी इच्छा शीघ्र पूर्ण होगी।" },
            5: { text: "बरु पाइअहिं बिद्या बिपुल बिबेकू। कौसिक सुकृष सुफल जिमि खेतू।।", kand: "बालकाण्ड", meaning: "जैसे विश्वामित्र जी की अच्छी खेती सफल हुई, वैसे ही अत्यधिक विद्या और उत्तम ज्ञान की प्राप्ति होगी।", significance: "सिद्धि - ज्ञान, शिक्षा या कार्य में उत्तम सफलता मिलेगी।" },
            6: { text: "मुदित मातु सब सखीं बोलाईं। मंगल गावन बहुबिधि गाईं।।", kand: "अयोध्याकाण्ड", meaning: "प्रसन्न होकर सभी माताओं ने सखियों को बुलाया और अनेक प्रकार से मंगल गीत गाए।", significance: "शुभ - घर में उत्सव और आनंद का वातावरण बनेगा।" },
            7: { text: "तात स्वर्ग अपबर्ग सुख धरिअ तुला एक अंग। तुलि न सकहिं मिलि जो सुख लव सतसंग।।", kand: "बालकाण्ड", meaning: "स्वर्ग और मोक्ष के सुख को एक पलड़े में रखा जाए, तो भी वे सत्संग से मिलने वाले सुख की बराबरी नहीं कर सकते।", significance: "सावधानी - सत्संग और सही मार्गदर्शन से ही कार्य बनेगा, अकेले हठ न करें।" },
            8: { text: "कबहुँक जिय होइ बहुत अनुरागा। देखि सुभाव सुफल बड़भागा।।", kand: "अयोध्याकाण्ड", meaning: "कभी-कभी हृदय में अत्यधिक प्रेम उमड़ आता है। उनके स्वभाव को देखकर मनुष्य स्वयं को अत्यंत भाग्यशाली समझता है।", significance: "प्रतीक्षा - मन में संतोष रखें, शुभ फल समय पर प्राप्त होगा।" },
            9: { text: "बंदउँ मुनिपद कंज रामायन जेहिं निरमेउ। सिय समेत प्रिय लखन सहित जेहिं रामहि प्रेमेउ।।", kand: "बालकाण्ड", meaning: "मैं उन वाल्मीकि मुनि के चरण कमलों की वंदना करता हूँ जिन्होंने रामायण की रचना की और सीता-लक्ष्मण सहित प्रभु राम से प्रेम किया।", significance: "सिद्धि - भक्ति और बड़ों के आशीर्वाद से कार्य पूर्ण होगा।" }
        };

        const gridElement = document.getElementById('grid');

        // Render 15x15 Grid
        for (let r = 0; r < 15; r++) {
            const rowDiv = document.createElement('div');
            rowDiv.className = 'grid-row';
            for (let c = 0; c < 15; c++) {
                const cell = document.createElement('div');
                cell.className = 'grid-cell';
                cell.innerText = gridData[r][c];
                cell.onclick = () => processSelection(r, c);
                rowDiv.appendChild(cell);
            }
            gridElement.appendChild(rowDiv);
        }

        function processSelection(startRow, startCol) {
            const flatGrid = gridData.flat();
            const startIndex = startRow * 15 + startCol;
            let selectedChars = [];
            
            for (let k = 0; k < 25; k++) {
                const currentIndex = (startIndex + 9 * k) % 225;
                selectedChars.push(flatGrid[currentIndex]);
            }

            // Simple deterministic mapping for demo purposes based on first letter
            const charCode = selectedChars[0].charCodeAt(0);
            const chaupaiId = (charCode % 9) + 1;
            
            displayResult(chaupais[chaupaiId]);
        }

        function displayResult(chaupai) {
            document.getElementById('chaupai-text').innerText = chaupai.text;
            document.getElementById('kand').innerText = "कांड: " + chaupai.kand;
            document.getElementById('chaupai-meaning').innerText = chaupai.meaning;
            document.getElementById('chaupai-significance').innerText = chaupai.significance;
            document.getElementById('result-area').style.display = 'block';
            window.scrollTo({top: document.getElementById('result-area').offsetTop, behavior: 'smooth'});
        }
    </script>
</body>
</html>

# Ramshalaka-prasnawali 