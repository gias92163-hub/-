<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>জন্ম নিবন্ধন সংশোধন ফরম - ১১</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; background: #f0f2f5; }
        .container { max-width: 900px; margin: 0 auto; background: white; padding: 30px; border-radius: 10px; box-shadow: 0 0 20px rgba(0,0,0,0.1); }
        h1 { text-align: center; color: #1e3a8a; }
        label { display: block; margin: 12px 0 6px; font-weight: bold; }
        input, textarea { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 5px; box-sizing: border-box; }
        button { 
            background: #1e40af; color: white; padding: 14px 30px; 
            border: none; border-radius: 6px; cursor: pointer; 
            font-size: 18px; margin-top: 20px; width: 100%; 
        }
        button:hover { background: #1e3a8a; }
        .success { color: green; margin-top: 10px; }
    </style>
</head>
<body>
    <div class="container">
        <h1>জন্ম নিবন্ধন সংশোধন ফরম (ফরম-১১)</h1>
        
        <form id="correctionForm">
            <!-- আপনার প্রয়োজন অনুসারে ফিল্ড যোগ করুন -->
            <label>আবেদনকারীর নাম:</label>
            <input type="text" id="applicantName" placeholder="আপনার নাম লিখুন" required>

            <label>আবেদনের তারিখ:</label>
            <input type="date" id="applicationDate" required>

            <label>ব্যক্তির নাম (বাংলা):</label>
            <input type="text" id="nameBn" required>

            <label>ব্যক্তির নাম (ইংরেজি):</label>
            <input type="text" id="nameEn" required>

            <label>জন্ম তারিখ:</label>
            <input type="date" id="birthDate" required>

            <label>পিতার নাম (বাংলা):</label>
            <input type="text" id="fatherBn">

            <label>পিতার নাম (ইংরেজি):</label>
            <input type="text" id="fatherEn">

            <label>মাতার নাম (বাংলা):</label>
            <input type="text" id="motherBn">

            <label>মাতার নাম (ইংরেজি):</label>
            <input type="text" id="motherEn">

            <label>জন্মস্থান (বাংলা):</label>
            <textarea id="birthPlaceBn" rows="2"></textarea>

            <label>জন্মস্থান (ইংরেজি):</label>
            <textarea id="birthPlaceEn" rows="2"></textarea>

            <button type="button" onclick="generateAndDownload()">Word ফাইল ডাউনলোড করুন</button>
        </form>

        <p id="status" class="success"></p>
    </div>

    <script>
        function generateAndDownload() {
            const status = document.getElementById('status');
            status.textContent = 'ফাইল তৈরি হচ্ছে...';

            // ফর্ম থেকে ডাটা সংগ্রহ
            const data = {
                applicantName: document.getElementById('applicantName').value || "আবেদনকারী",
                applicationDate: document.getElementById('applicationDate').value || new Date().toLocaleDateString('bn-BD'),
                nameBn: document.getElementById('nameBn').value,
                nameEn: document.getElementById('nameEn').value,
                birthDate: document.getElementById('birthDate').value,
                fatherBn: document.getElementById('fatherBn').value,
                fatherEn: document.getElementById('fatherEn').value,
                motherBn: document.getElementById('motherBn').value,
                motherEn: document.getElementById('motherEn').value,
                birthPlaceBn: document.getElementById('birthPlaceBn').value,
                birthPlaceEn: document.getElementById('birthPlaceEn').value,
            };

            // বিস্তারিত টেক্সট কনটেন্ট
            let content = `জন্ম নিবন্ধন সংশোধন ফরম - ১১\n\n`;
            content += `আবেদনকারীর নাম: ${data.applicantName}\n`;
            content += `আবেদনের তারিখ: ${data.applicationDate}\n\n`;
            content += `১। ওয়েব উজ্জ্বল ব্যক্তির নাম: ${data.nameBn} (${data.nameEn})\n`;
            content += `২। জন্ম তারিখ: ${data.birthDate}\n`;
            content += `পিতার নাম: ${data.fatherBn} (${data.fatherEn})\n`;
            content += `মাতার নাম: ${data.motherBn} (${data.motherEn})\n`;
            content += `জন্মস্থান: ${data.birthPlaceBn}\n`;
            content += `জন্মস্থান (ইংরেজি): ${data.birthPlaceEn}\n\n`;
            content += `সংশোধনের কারণ: ফর্মে উল্লেখিত ভুল সংশোধন করা হয়েছে।\n`;

            // ফাইল তৈরি ও ডাউনলোড
            const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const link = document.createElement('a');
            link.href = url;
            link.download = `সংশোধিত_ফরম_11_${data.nameBn || 'নামহীন'}.txt`;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            URL.revokeObjectURL(url);

            status.textContent = '✅ ফাইল সফলভাবে ডাউনলোড হয়েছে!';
            
            // পরবর্তীতে পূর্ণাঙ্গ .docx চাইলে জানাবেন
        }
    </script>
</body>
</html>
