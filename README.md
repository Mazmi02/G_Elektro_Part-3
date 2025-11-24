<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu AGC (Automatic Generation Control)?", "id": "Pengatur Frekuensi Pembangkit Otomatis." },
  { "en": "Apa Fungsi Governor Droop?", "id": "Berbagi Beban Paralel Generator." },
  { "en": "Apa Itu Load Frequency Control (LFC)?", "id": "Menjaga Frekuensi Sistem Stabil." },
  { "en": "Apa Itu Area Control Error (ACE)?", "id": "Selisih Daya Dan Frekuensi." },
  { "en": "Apa Itu Blackout Grid?", "id": "Padam Listrik Total Sistem." },
  { "en": "Apa Itu Rolling Blackout?", "id": "Pemadaman Bergilir Terencana." },
  { "en": "Apa Itu Brownout Listrik?", "id": "Tegangan Turun Drastis Sesaat." },
  { "en": "Apa Itu Voltage Instability?", "id": "Ketidakstabilan Tegangan Sistem." },
  { "en": "Penyebab Voltage Collapse Adalah?", "id": "Kekurangan Daya Reaktif VAR." },
  { "en": "Apa Itu PV Curve?", "id": "Kurva Daya Aktif Tegangan." },
  { "en": "Apa Itu QV Curve?", "id": "Kurva Daya Reaktif Tegangan." },
  { "en": "Titik Hidung Kurva PV Menandakan?", "id": "Batas Stabilitas Tegangan." },
  { "en": "Apa Itu Critical Clearing Angle?", "id": "Sudut Maksimal Pemutusan Gangguan." },
  { "en": "Apa Itu Equal Area Criterion?", "id": "Metode Analisis Stabilitas Transien." },
  { "en": "Apa Itu Swing Equation Generator?", "id": "Persamaan Gerak Rotor Generator." },
  { "en": "Apa Itu Inertia Constant H?", "id": "Konstanta Kelembaman Rotor Mesin." },
  { "en": "Satuan Konstanta Inersia Adalah?", "id": "Mega Joule Per MVA." },
  { "en": "Apa Itu Infinite Bus?", "id": "Bus Tegangan Frekuensi Tetap." },
  { "en": "Impedansi Infinite Bus Adalah?", "id": "0 Ohm." },
  { "en": "Apa Itu Fault Ride Through?", "id": "Tetap Terkoneksi Saat Gangguan." },
  { "en": "Apa Itu LVRT (Low Voltage Ride Through)?", "id": "Tahan Tegangan Rendah Sesaat." },
  { "en": "Inverter Grid Tie Wajib Memiliki Fitur?", "id": "Anti Islanding Protection." },
  { "en": "Apa Itu TSR (Tip Speed Ratio)?", "id": "Rasio Kecepatan Ujung Baling." },
  { "en": "Rumus TSR Turbin Angin?", "id": "Kecepatan Ujung Bagi Angin." },
  { "en": "Apa Itu Yaw Drive Turbin Angin?", "id": "Motor Pemutar Hadap Angin." },
  { "en": "Apa Itu Pitch Drive Turbin Angin?", "id": "Motor Pengatur Sudut Baling." },
  { "en": "Apa Itu Furling Turbin Angin?", "id": "Mekanisme Perlindungan Angin Kencang." },
  { "en": "Apa Itu Nacelle Turbin Angin?", "id": "Rumah Generator Di Atas." },
  { "en": "Apa Itu Anemometer Ultrasonic?", "id": "Ukur Angin Tanpa Baling." },
  { "en": "Apa Itu Wind Vane?", "id": "Penunjuk Arah Mata Angin." },
  { "en": "Generator Turbin Angin Sering Menggunakan?", "id": "DFIG Double Fed Induction." },
  { "en": "Apa Itu DFIG (Double Fed Induction Generator)?", "id": "Generator Induksi Umpan Ganda." },
  { "en": "Keunggulan DFIG Adalah?", "id": "Konverter Daya Lebih Kecil." },
  { "en": "Apa Itu PMSG (Permanent Magnet Synchronous)?", "id": "Generator Magnet Permanen Sinkron." },
  { "en": "Keunggulan PMSG Adalah?", "id": "Tanpa Gearbox Direct Drive." },
  { "en": "Apa Itu Gearbox Rasio Tinggi?", "id": "Menaikkan Putaran Rendah Baling." },
  { "en": "Apa Itu Betz Limit?", "id": "Efisiensi Maksimal Turbin Angin." },
  { "en": "Nilai Betz Limit Adalah?", "id": "59,3 Persen." },
  { "en": "Apa Itu Cut In Wind Speed?", "id": "Kecepatan Mulai Berputar." },
  { "en": "Apa Itu Cut Out Wind Speed?", "id": "Kecepatan Berhenti Demi Keamanan." },
  { "en": "Apa Itu Kelvin Double Bridge?", "id": "Jembatan Ukur Tahanan Rendah." },
  { "en": "Kelvin Double Bridge Menghilangkan Efek?", "id": "Tahanan Kontak Kabel Lead." },
  { "en": "Apa Itu Wheatstone Bridge?", "id": "Jembatan Ukur Tahanan Sedang." },
  { "en": "Apa Itu Megger Earth Tester?", "id": "Alat Ukur Tahanan Tanah." },
  { "en": "Metode Jatuh Tegangan Menggunakan?", "id": "2 Paku Pasak Bantu." },
  { "en": "Jarak Paku Earth Tester Standar?", "id": "5 Sampai 10 Meter." },
  { "en": "Apa Itu Creeping Pada KWh Meter?", "id": "Piringan Putar Tanpa Beban." },
  { "en": "Penyebab Creeping KWh Meter?", "id": "Tegangan Lebih Atau Gesekan." },
  { "en": "Lubang Pada Piringan KWh Meter Berfungsi?", "id": "Mencegah Creeping." },
  { "en": "Apa Itu Phantom Loading?", "id": "Beban Semu Untuk Kalibrasi." },
  { "en": "Tujuan Phantom Loading Adalah?", "id": "Hemat Daya Saat Pengujian." },
  { "en": "Apa Itu Burden CT?", "id": "Beban Pada Sekunder CT." },
  { "en": "Satuan Burden CT Adalah?", "id": "Volt Ampere." },
  { "en": "Apa Itu CT Ratio Error?", "id": "Kesalahan Rasio Arus CT." },
  { "en": "Apa Itu Phase Angle Error CT?", "id": "Kesalahan Sudut Fasa CT." },
  { "en": "Kelas Akurasi CT 0.2 Digunakan Untuk?", "id": "Meter Transaksi Energi Presisi." },
  { "en": "Kelas Akurasi CT 5P20 Digunakan Untuk?", "id": "Proteksi Relay Arus Lebih." },
  { "en": "Arti Kode 5P20 Pada CT?", "id": "Error 5 Persen Saat 20xIn." },
  { "en": "Apa Itu Rogowski Coil?", "id": "Sensor Arus Kumparan Udara." },
  { "en": "Output Rogowski Coil Adalah?", "id": "Tegangan Proporsional Turunan Arus." },
  { "en": "Kelebihan Rogowski Coil Adalah?", "id": "Fleksibel Dan Tidak Jenuh." },
  { "en": "Apa Itu Hall Effect Transducer?", "id": "Sensor Arus DC Dan AC." },
  { "en": "Apa Itu Shunt Resistor DC?", "id": "Resistor Presisi Ukur Arus." },
  { "en": "Tegangan Jatuh Shunt Standar Adalah?", "id": "50 miliVolt Atau 75 miliVolt." },
  { "en": "Apa Itu Osilator Colpitts?", "id": "Osilator Pembagi Tegangan Kapasitif." },
  { "en": "Apa Itu Osilator Hartley?", "id": "Osilator Pembagi Tegangan Induktif." },
  { "en": "Apa Itu Osilator Clapp?", "id": "Modifikasi Colpitts Lebih Stabil." },
  { "en": "Apa Itu Osilator Pierce?", "id": "Osilator Kristal Paling Umum." },
  { "en": "Apa Itu Phase Shift Oscillator?", "id": "Osilator Geser Fasa RC." },
  { "en": "Osilator Wien Bridge Digunakan Untuk?", "id": "Pembangkit Sinus Audio Presisi." },
  { "en": "Apa Itu Relaxation Oscillator?", "id": "Pembangkit Gelombang Non Sinus." },
  { "en": "Apa Itu Schmitt Trigger Oscillator?", "id": "Osilator Gelombang Kotak Sederhana." },
  { "en": "Apa Itu Barkhausen Criterion?", "id": "Syarat Terjadinya Osilasi Stabil." },
  { "en": "Total Penguatan Loop Osilator Harus?", "id": "Sama Dengan 1." },
  { "en": "Total Geseran Fasa Loop Harus?", "id": "0 Atau 360 Derajat." },
  { "en": "Apa Itu Filter Butterworth?", "id": "Respon Frekuensi Paling Datar." },
  { "en": "Apa Itu Filter Chebyshev?", "id": "Cut Off Curam Ada Ripple." },
  { "en": "Apa Itu Filter Bessel?", "id": "Respon Fasa Paling Linier." },
  { "en": "Apa Itu Filter Elliptic?", "id": "Cut Off Sangat Curam." },
  { "en": "Apa Itu Sallen Key Topology?", "id": "Rangkaian Filter Aktif Populer." },
  { "en": "Apa Itu Multiple Feedback Topology?", "id": "Rangkaian Filter Aktif Stabil." },
  { "en": "Apa Itu Order Filter?", "id": "Tingkat Kecuraman Cut Off." },
  { "en": "Filter Orde 1 Memiliki Kemiringan?", "id": "20 dB Per Dekade." },
  { "en": "Filter Orde 2 Memiliki Kemiringan?", "id": "40 dB Per Dekade." },
  { "en": "Apa Itu Cut Off Frequency -3dB?", "id": "Daya Turun Setengah." },
  { "en": "Apa Itu Pass Band?", "id": "Frekuensi Yang Dilewatkan." },
  { "en": "Apa Itu Stop Band?", "id": "Frekuensi Yang Diredam." },
  { "en": "Apa Itu Roll Off?", "id": "Kemiringan Grafik Filter." },
  { "en": "Apa Itu DSP (Digital Signal Processing)?", "id": "Pengolah Sinyal Digital." },
  { "en": "Apa Itu FFT (Fast Fourier Transform)?", "id": "Ubah Waktu Ke Frekuensi." },
  { "en": "Apa Itu DFT (Discrete Fourier Transform)?", "id": "Transformasi Fourier Diskrit." },
  { "en": "Apa Itu FIR Filter?", "id": "Finite Impulse Response." },
  { "en": "Apa Itu IIR Filter?", "id": "Infinite Impulse Response." },
  { "en": "Keunggulan FIR Filter Adalah?", "id": "Fasa Selalu Linier." },
  { "en": "Keunggulan IIR Filter Adalah?", "id": "Komputasi Lebih Hemat." },
  { "en": "Apa Itu ADC Sampling Rate?", "id": "Kecepatan Ambil Sampel." },
  { "en": "Apa Itu Aliasing Noise?", "id": "Frekuensi Hantu Akibat Sampling." },
  { "en": "Apa Itu Anti Aliasing Filter?", "id": "Low Pass Filter Sebelum ADC." },
  { "en": "Apa Itu Gain Margin?", "id": "Batas Kestabilan Penguatan Sistem." },
  { "en": "Apa Itu Phase Margin?", "id": "Batas Kestabilan Fasa Sistem." },
  { "en": "Apa Itu Overshoot Respon?", "id": "Lonjakan Melebihi Setpoint." },
  { "en": "Apa Itu Rise Time?", "id": "Waktu Naik 10 Ke 90 Persen." },
  { "en": "Apa Itu Settling Time?", "id": "Waktu Stabil Di Setpoint." },
  { "en": "Apa Itu Dead Time Proses?", "id": "Waktu Tunda Respon Awal." },
  { "en": "Apa Itu Steady State Error?", "id": "Selisih Nilai Akhir Dan Setpoint." },
  { "en": "Apa Itu Mode Fiber Single Mode?", "id": "Satu Lintasan Cahaya Lurus." },
  { "en": "Apa Itu Mode Fiber Multi Mode?", "id": "Banyak Pantulan Cahaya." },
  { "en": "Diameter Inti Fiber Single Mode?", "id": "9 Mikron." },
  { "en": "Diameter Inti Fiber Multi Mode?", "id": "50 Atau 62,5 Mikron." },
  { "en": "Warna Jaket Kabel Single Mode?", "id": "Kuning." },
  { "en": "Warna Jaket Kabel Multi Mode?", "id": "Oranye Atau Aqua." },
  { "en": "Sumber Cahaya Single Mode Adalah?", "id": "Laser." },
  { "en": "Sumber Cahaya Multi Mode Adalah?", "id": "LED." },
  { "en": "Apa Itu Numerical Aperture Fiber?", "id": "Sudut Penerimaan Cahaya." },
  { "en": "Apa Itu Dispersion Fiber Optik?", "id": "Pelebaran Pulsa Cahaya." },
  { "en": "Apa Itu Chromatic Dispersion?", "id": "Beda Kecepatan Warna Cahaya." },
  { "en": "Apa Itu Modal Dispersion?", "id": "Beda Lintasan Mode Cahaya." },
  { "en": "Apa Itu Splicing Loss?", "id": "Rugi Sambungan Fiber." },
  { "en": "Batas Rugi Fusion Splicing?", "id": "0,02 dB." },
  { "en": "Apa Itu Mechanical Splice?", "id": "Sambungan Fiber Tanpa Las." },
  { "en": "Apa Itu Pigtail Fiber?", "id": "Kabel Ujung Konektor Satu Sisi." },
  { "en": "Apa Itu Patch Cord?", "id": "Kabel Konektor Dua Sisi." },
  { "en": "Apa Itu ODF (Optical Distribution Frame)?", "id": "Rak Terminasi Kabel Fiber." },
  { "en": "Apa Itu Tegangan Langkah (Step Voltage)?", "id": "Beda Potensial Antara Dua Kaki." },
  { "en": "Apa Itu Tegangan Sentuh (Touch Voltage)?", "id": "Beda Potensial Tangan Dan Kaki." },
  { "en": "Apa Itu GPR (Ground Potential Rise)?", "id": "Kenaikan Tegangan Tanah Saat Gangguan." },
  { "en": "Apa Itu Mesh Grounding?", "id": "Jaring Kawat Tanam." },
  { "en": "Apa Itu Ground Rod?", "id": "Batang Tembaga Tanam Vertikal." },
  { "en": "Apa Itu Chemical Earthing?", "id": "Grounding Dengan Campuran Kimia." },
  { "en": "Apa Itu Bentonite?", "id": "Tanah Liat Penurun Tahanan." },
  { "en": "Tahanan Grounding Yang Baik Adalah?", "id": "Di Bawah 5 Ohm." },
  { "en": "Tahanan Grounding Ruang Server?", "id": "Di Bawah 1 Ohm." },
  { "en": "Apa Itu Bonding Jumper?", "id": "Kabel Penyama Potensial." },
  { "en": "Apa Itu Isolated Ground?", "id": "Grounding Terpisah Dari Struktur." },
  { "en": "Apa Itu Floating Ground?", "id": "Ground Tidak Terhubung Bumi." },
  { "en": "Apa Itu Wafer Silikon?", "id": "Piringan Bahan Dasar Chip." },
  { "en": "Apa Itu Lithography?", "id": "Mencetak Pola Sirkuit Chip." },
  { "en": "Apa Itu Etching Semikonduktor?", "id": "Mengikis Lapisan Material." },
  { "en": "Apa Itu Doping Semikonduktor?", "id": "Menambah Zat Pengotor." },
  { "en": "Doping Tipe N Menambah Apa?", "id": "Elektron Bebas." },
  { "en": "Doping Tipe P Menambah Apa?", "id": "Hole Atau Lubang." },
  { "en": "Apa Itu PN Junction?", "id": "Pertemuan Tipe P Dan N." },
  { "en": "Apa Itu Depletion Region?", "id": "Daerah Kosong Muatan." },
  { "en": "Apa Itu Band Gap Energy?", "id": "Energi Minimal Elektron Loncat." },
  { "en": "Band Gap Silikon Adalah?", "id": "1,1 Elektron Volt." },
  { "en": "Band Gap Germanium Adalah?", "id": "0,66 Elektron Volt." },
  { "en": "Band Gap Gallium Nitride Adalah?", "id": "3,4 Elektron Volt." },
  { "en": "Keunggulan Wide Band Gap (WBG)?", "id": "Tahan Tegangan Suhu Tinggi." },
  { "en": "Apa Itu FinFET?", "id": "Transistor 3 Dimensi Sirip." },
  { "en": "Apa Itu Moore's Law?", "id": "Transistor Ganda Tiap 2 Tahun." },
  { "en": "Apa Itu FPGA Logic Cells?", "id": "Unit Dasar Logika FPGA." },
  { "en": "Apa Itu Bitstream FPGA?", "id": "File Konfigurasi Hardware." },
  { "en": "Apa Itu VHDL?", "id": "Bahasa Deskripsi Hardware." },
  { "en": "Apa Itu Verilog?", "id": "Bahasa Deskripsi Hardware." },
  { "en": "Apa Itu SoC (System On Chip)?", "id": "Komputer Lengkap Satu Chip." },
  { "en": "Apa Itu Microcontroller Watchdog?", "id": "Reset Otomatis Jika Hang." },
  { "en": "Apa Itu Brown Out Reset?", "id": "Reset Saat Tegangan Turun." },
  { "en": "Apa Itu ADC Resolution?", "id": "Ketelitian Konversi Analog Digital." },
  { "en": "ADC 10 Bit Memiliki Nilai?", "id": "0 Sampai 1023." },
  { "en": "ADC 12 Bit Memiliki Nilai?", "id": "0 Sampai 4095." },
  { "en": "Apa Itu Sampling Rate?", "id": "Kecepatan Ambil Sampel." },
  { "en": "Apa Itu Nyquist Frequency?", "id": "Setengah Frekuensi Sampling." },
  { "en": "Apa Itu Aliasing Signal?", "id": "Frekuensi Palsu Akibat Sampling." },
  { "en": "Apa Itu DAC R-2R Ladder?", "id": "Metode Konversi Digital Analog Resistor." },
  { "en": "Apa Itu PWM Duty Cycle?", "id": "Rasio Waktu On Per Periode." },
  { "en": "Apa Itu I2C Protocol?", "id": "Komunikasi Serial 2 Kabel." },
  { "en": "Kabel I2C Terdiri Dari?", "id": "SDA Dan SCL." },
  { "en": "Apa Itu SPI Protocol?", "id": "Komunikasi Serial 4 Kabel." },
  { "en": "Kabel SPI Terdiri Dari?", "id": "MISO MOSI SCK SS." },
  { "en": "Apa Itu UART Protocol?", "id": "Komunikasi Asinkron TX RX." },
  { "en": "Apa Itu Baud Rate?", "id": "Kecepatan Simbol Data." },
  { "en": "Apa Itu Parity Bit?", "id": "Bit Cek Kesalahan Sederhana." },
  { "en": "Apa Itu RS232 Level?", "id": "Tegangan Positif Negatif 12V." },
  { "en": "Apa Itu RS485 Differential?", "id": "Tegangan Beda Dua Kabel." },
  { "en": "Kelebihan RS485 Adalah?", "id": "Tahan Noise Jarak Jauh." },
  { "en": "Apa Itu Termination Resistor RS485?", "id": "120 Ohm Di Ujung Kabel." },
  { "en": "Apa Itu Modbus Master?", "id": "Pengendali Komunikasi." },
  { "en": "Apa Itu Modbus Slave?", "id": "Perangkat Yang Dikendalikan." },
  { "en": "Apa Itu Modbus Register?", "id": "Alamat Memori Data." },
  { "en": "Apa Itu Holding Register?", "id": "Data Baca Tulis Analog." },
  { "en": "Apa Itu Input Register?", "id": "Data Baca Saja Analog." },
  { "en": "Apa Itu Coil Status?", "id": "Data Baca Tulis Digital." },
  { "en": "Apa Itu Input Status?", "id": "Data Baca Saja Digital." },
  { "en": "Apa Itu SCADA Tag?", "id": "Nama Variabel Data Sistem." },
  { "en": "Apa Itu HMI Screen?", "id": "Tampilan Antarmuka Operator." },
  { "en": "Apa Itu Alarm Logging?", "id": "Pencatatan Kejadian Alarm." },
  { "en": "Apa Itu Data Historian?", "id": "Database Riwayat Proses." },
  { "en": "Apa Itu OEE (Overall Equipment Effectiveness)?", "id": "Ukuran Efektivitas Mesin." },
  { "en": "Komponen OEE Adalah?", "id": "Availability Performance Quality." },
  { "en": "Apa Itu Preventive Maintenance?", "id": "Perawatan Berkala Terjadwal." },
  { "en": "Apa Itu Predictive Maintenance?", "id": "Perawatan Berdasarkan Kondisi." },
  { "en": "Apa Itu Corrective Maintenance?", "id": "Perbaikan Setelah Rusak." },
  { "en": "Apa Itu MTBF (Mean Time Between Failure)?", "id": "Rata Rata Waktu Antar Kerusakan." },
  { "en": "Apa Itu MTTR (Mean Time To Repair)?", "id": "Rata Rata Waktu Perbaikan." },
  { "en": "Apa Itu Passband Ripple?", "id": "Gelombang Pada Frekuensi Lolos." },
  { "en": "Apa Itu Stopband Attenuation?", "id": "Besarnya Redaman Frekuensi Stop." },
  { "en": "Apa Itu Transition Band Filter?", "id": "Wilayah Antara Passband Dan Stopband." },
  { "en": "Apa Itu Group Delay?", "id": "Tunda Waktu Sinyal Lewat Filter." },
  { "en": "Apa Itu Phase Delay?", "id": "Tunda Fasa Sinyal Lewat Filter." },
  { "en": "Apa Itu Notch Filter Frekuensi 50Hz?", "id": "Membuang Dengung Jala Jala Listrik." },
  { "en": "Apa Itu Comb Filter?", "id": "Filter Dengan Banyak Notch Berulang." },
  { "en": "Apa Itu All Pass Filter?", "id": "Mengubah Fasa Tanpa Ubah Amplitudo." },
  { "en": "Apa Itu S-Parameter S11?", "id": "Koefisien Pantulan Input Return Loss." },
  { "en": "Apa Itu S-Parameter S21?", "id": "Koefisien Transmisi Maju Gain." },
  { "en": "Apa Itu S-Parameter S12?", "id": "Koefisien Transmisi Mundur Isolasi." },
  { "en": "Apa Itu S-Parameter S22?", "id": "Koefisien Pantulan Output." },
  { "en": "Nilai S11 Yang Baik Adalah?", "id": "Sangat Kecil Atau Negatif Besar." },
  { "en": "Nilai S21 Yang Baik Untuk Amplifier?", "id": "Positif Besar Atau Gain Tinggi." },
  { "en": "Apa Itu Vector Network Analyzer (VNA)?", "id": "Alat Ukur Parameter S RF." },
  { "en": "Apa Itu Calibration Kit VNA?", "id": "Standar Open Short Load." },
  { "en": "Apa Itu Through Calibration?", "id": "Kalibrasi Transmisi Langsung." },
  { "en": "Apa Itu ECG (Electrocardiogram)?", "id": "Rekam Sinyal Listrik Jantung." },
  { "en": "Apa Itu EEG (Electroencephalogram)?", "id": "Rekam Sinyal Listrik Otak." },
  { "en": "Apa Itu EMG (Electromyogram)?", "id": "Rekam Sinyal Listrik Otot." },
  { "en": "Elektroda Medis Menggunakan Bahan?", "id": "Perak Klorida AgCl." },
  { "en": "Apa Itu Instrumentation Amplifier Medis?", "id": "Penguat Sinyal Biologis Presisi." },
  { "en": "Apa Syarat Utama Amplifier Medis?", "id": "CMRR Tinggi Dan Isolasi Aman." },
  { "en": "Apa Itu Defibrillator?", "id": "Penyuci Jantung Dengan Kejut Listrik." },
  { "en": "Apa Itu Pacemaker?", "id": "Alat Pacu Jantung Implan." },
  { "en": "Baterai Pacemaker Harus Tahan?", "id": "Bertahun Tahun Tanpa Ganti." },
  { "en": "Apa Itu Bathtub Curve?", "id": "Kurva Laju Kegagalan Komponen." },
  { "en": "Fase Awal Bathtub Curve Adalah?", "id": "Infant Mortality Kegagalan Dini." },
  { "en": "Fase Tengah Bathtub Curve Adalah?", "id": "Masa Pakai Normal Stabil." },
  { "en": "Fase Akhir Bathtub Curve Adalah?", "id": "Wear Out Kegagalan Penuaan." },
  { "en": "Apa Itu MTBF (Mean Time Between Failures)?", "id": "Rata Rata Waktu Antar Kerusakan." },
  { "en": "Apa Itu MTTF (Mean Time To Failure)?", "id": "Rata Rata Waktu Sampai Rusak." },
  { "en": "MTTF Digunakan Untuk Komponen?", "id": "Yang Tidak Bisa Diperbaiki." },
  { "en": "Apa Itu FIT Rate (Failure In Time)?", "id": "Kegagalan Per Satu Miliar Jam." },
  { "en": "Apa Itu Derating Komponen?", "id": "Menurunkan Beban Agar Awet." },
  { "en": "Apa Itu Redundansi Sistem N+1?", "id": "Satu Cadangan Untuk N Alat." },
  { "en": "Apa Itu Hot Swappable?", "id": "Ganti Komponen Saat Mesin Nyala." },
  { "en": "Apa Itu Cold Swappable?", "id": "Ganti Komponen Saat Mesin Mati." },
  { "en": "Apa Itu Availability 99.999%?", "id": "Five Nines High Availability." },
  { "en": "Waktu Downtime Five Nines Setahun?", "id": "Hanya Sekitar 5 Menit." },
  { "en": "Apa Itu Single Point Of Failure?", "id": "Satu Rusak Semua Mati." },
  { "en": "Apa Itu Fail Safe Design?", "id": "Rusak Ke Kondisi Aman." },
  { "en": "Apa Itu Fault Tolerance?", "id": "Tetap Jalan Walau Ada Rusak." },
  { "en": "Apa Itu Error Correction Code (ECC)?", "id": "Memori Bisa Perbaiki Data Corrupt." },
  { "en": "Apa Itu Parity Memory?", "id": "Memori Hanya Deteksi Error." },
  { "en": "Apa Itu RAID 1 Mirroring?", "id": "Dua Hardisk Data Kembar." },
  { "en": "Apa Itu RAID 0 Striping?", "id": "Dua Hardisk Data Terbagi Cepat." },
  { "en": "Apa Itu RAID 5?", "id": "Data Dan Parity Tersebar." },
  { "en": "Apa Itu EMI Conducted Emission?", "id": "Gangguan Lewat Kabel Listrik." },
  { "en": "Apa Itu EMI Radiated Emission?", "id": "Gangguan Lewat Udara." },
  { "en": "Apa Itu LISN (Line Impedance Stabilization Network)?", "id": "Alat Uji EMI Conducted." },
  { "en": "Apa Itu Anechoic Chamber?", "id": "Ruang Kedap Gema Elektromagnetik." },
  { "en": "Dinding Anechoic Chamber Dilapisi?", "id": "Busa Penyerap Gelombang Radio." },
  { "en": "Apa Itu EMC Compliance Test?", "id": "Uji Standar Kompatibilitas Elektromagnetik." },
  { "en": "Standar EMC Eropa Adalah?", "id": "CE Marking." },
  { "en": "Standar EMC Amerika Adalah?", "id": "FCC." },
  { "en": "Apa Itu Near Field Probe?", "id": "Pelacak Sumber Noise Jarak Dekat." },
  { "en": "Probe H-Field Mendeteksi?", "id": "Medan Magnet." },
  { "en": "Probe E-Field Mendeteksi?", "id": "Medan Listrik." },
  { "en": "Apa Itu Shielding Effectiveness?", "id": "Kemampuan Perisai Meredam Sinyal." },
  { "en": "Satuan Shielding Effectiveness Adalah?", "id": "Desibel dB." },
  { "en": "Apa Itu Gasket EMI?", "id": "Karet Konduktif Celah Casing." },
  { "en": "Apa Itu Fingerstock Gasket?", "id": "Plat Logam Pegas Celah Pintu." },
  { "en": "Apa Itu Ferrite Clamp?", "id": "Ferrite Jepit Pada Kabel." },
  { "en": "Apa Itu Twisted Pair Reject Noise?", "id": "Menolak Noise Induksi Sama." },
  { "en": "Apa Itu Galvanic Corrosion?", "id": "Korosi Kontak Dua Logam Beda." },
  { "en": "Logam Anodik Akan Mengalami?", "id": "Korosi Lebih Cepat." },
  { "en": "Logam Katodik Akan Mengalami?", "id": "Terlindung Dari Korosi." },
  { "en": "Apa Itu Sacrificial Anode?", "id": "Logam Tumbal Anti Karat." },
  { "en": "Bahan Anoda Tumbal Biasanya?", "id": "Magnesium Atau Seng." },
  { "en": "Apa Itu Impressed Current Protection?", "id": "Anti Karat Dengan Arus Listrik." },
  { "en": "Apa Itu Tin Plating?", "id": "Pelapisan Timah Pada Tembaga." },
  { "en": "Apa Itu Silver Plating?", "id": "Pelapisan Perak Konduktivitas Tinggi." },
  { "en": "Apa Itu Gold Plating?", "id": "Pelapisan Emas Anti Korosi." },
  { "en": "Konektor Emas Digunakan Untuk?", "id": "Sinyal Data Dan Audio Presisi." },
  { "en": "Apa Itu Contact Resistance?", "id": "Hambatan Titik Sambung." },
  { "en": "Apa Itu Wetting Current?", "id": "Arus Minimal Pembersih Kontak." },
  { "en": "Kontak Emas Membutuhkan Wetting Current?", "id": "Sangat Kecil." },
  { "en": "Kontak Perak Membutuhkan Wetting Current?", "id": "Lebih Besar Untuk Tembus Oksida." },
  { "en": "Apa Itu Arc Suppression Coil?", "id": "Koil Pemadam Busur Kontak." },
  { "en": "Apa Itu Blowout Magnet?", "id": "Magnet Peniup Busur Api DC." },
  { "en": "Di Mana Blowout Magnet Dipakai?", "id": "Relay Dan Kontaktor DC Besar." },
  { "en": "Apa Itu Vacuum Interrupter?", "id": "Botol Hampa Pemutus Arus." },
  { "en": "Kelebihan Vacuum Interrupter?", "id": "Jarak Kontak Sangat Pendek." },
  { "en": "Apa Itu Contact Bounce?", "id": "Getaran Kontak Saat Menutup." },
  { "en": "Apa Itu Contact Chatter?", "id": "Getaran Kontak Berulang Ulang." },
  { "en": "Apa Itu Bifurcated Contact?", "id": "Kontak Cabang Dua Lidah." },
  { "en": "Kelebihan Bifurcated Contact?", "id": "Keandalan Sinyal Kecil Tinggi." },
  { "en": "Apa Itu Mercury Wetted Relay?", "id": "Relay Basah Air Raksa." },
  { "en": "Kelebihan Mercury Relay?", "id": "Tanpa Bounce Awet." },
  { "en": "Kekurangan Mercury Relay?", "id": "Beracun Dan Harus Tegak." },
  { "en": "Apa Itu Latching Solenoid?", "id": "Solenoid Mengunci Magnet Permanen." },
  { "en": "Cara Melepas Latching Solenoid?", "id": "Balik Polaritas Tegangan." },
  { "en": "Apa Itu Proportional Solenoid?", "id": "Gerakan Sebanding Arus Input." },
  { "en": "Apa Itu Voice Coil Actuator?", "id": "Penggerak Linier Presisi Cepat." },
  { "en": "Prinsip Voice Coil Mirip Dengan?", "id": "Speaker Audio." },
  { "en": "Apa Itu Magnetostriction?", "id": "Berubah Bentuk Saat Ada Magnet." },
  { "en": "Suara Dengung Trafo Disebabkan Oleh?", "id": "Efek Magnetostriction Inti Besi." },
  { "en": "Apa Itu State Space Model?", "id": "Model Matematika Sistem Matriks." },
  { "en": "Apa Itu Matrix A Dalam State Space?", "id": "Matriks Sistem Atau State Matrix." },
  { "en": "Apa Itu Matrix B Dalam State Space?", "id": "Matriks Input Atau Kontrol." },
  { "en": "Apa Itu Matrix C Dalam State Space?", "id": "Matriks Output." },
  { "en": "Apa Itu Controllability Sistem?", "id": "Kemampuan Mengendalikan State Sistem." },
  { "en": "Apa Itu Observability Sistem?", "id": "Kemampuan Estimasi State Dari Output." },
  { "en": "Apa Itu Kalman Filter?", "id": "Estimator State Optimal Dengan Noise." },
  { "en": "Apa Itu Direct Torque Control (DTC)?", "id": "Kontrol Torsi Motor Tanpa Modulator." },
  { "en": "Kelebihan DTC Dibanding FOC Adalah?", "id": "Respon Torsi Lebih Cepat." },
  { "en": "Kekurangan DTC Adalah?", "id": "Ripple Torsi Dan Arus Tinggi." },
  { "en": "Apa Itu Flux Braking VFD?", "id": "Pengereman Dengan Menaikkan Fluks Motor." },
  { "en": "Apa Itu Marx Generator?", "id": "Pembangkit Tegangan Tinggi Impuls." },
  { "en": "Prinsip Kerja Marx Generator Adalah?", "id": "Cas Paralel Buang Seri." },
  { "en": "Apa Itu Cockcroft Walton Generator?", "id": "Pengganda Tegangan DC Bertingkat." },
  { "en": "Apa Itu Van de Graaff Generator?", "id": "Pembangkit Listrik Statis Mekanik." },
  { "en": "Apa Itu Tesla Coil?", "id": "Trafo Resonansi Tegangan Tinggi." },
  { "en": "Apa Itu Corona Camera?", "id": "Kamera Deteksi Sinar Ultraviolet Korona." },
  { "en": "Apa Itu Partial Discharge Pattern?", "id": "Pola Tampilan Sinyal PD." },
  { "en": "Apa Itu PRPD (Phase Resolved Partial Discharge)?", "id": "Pola PD Terhadap Fasa AC." },
  { "en": "Apa Itu Tan Delta Tip Up Test?", "id": "Uji Kenaikan Tan Delta Tegangan." },
  { "en": "Apa Itu VLF Withstand Test?", "id": "Uji Tahan Tegangan Frekuensi Rendah." },
  { "en": "Apa Itu DAC (Damped AC) Test?", "id": "Uji Kabel Tegangan Osilasi Redam." },
  { "en": "Apa Itu Power Line Carrier (PLC) HV?", "id": "Komunikasi Via Kabel Tegangan Tinggi." },
  { "en": "Apa Fungsi Line Trap (Wave Trap)?", "id": "Memblokir Sinyal Frekuensi Tinggi." },
  { "en": "Apa Fungsi Coupling Capacitor Voltage Transformer?", "id": "Sensor Tegangan Dan Kopling PLC." },
  { "en": "Apa Itu Peterson Coil?", "id": "Kumparan Penbumian Titik Netral." },
  { "en": "Fungsi Peterson Coil Adalah?", "id": "Meredam Arus Gangguan Tanah Sesaat." },
  { "en": "Apa Itu Arc Suppression Coil?", "id": "Nama Lain Peterson Coil." },
  { "en": "Apa Itu Resonant Grounding?", "id": "Sistem Grounding Dengan Peterson Coil." },
  { "en": "Apa Itu Solidly Grounded System?", "id": "Netral Terhubung Langsung Ke Tanah." },
  { "en": "Apa Itu Resistance Grounded System?", "id": "Netral Terhubung Lewat Resistor." },
  { "en": "Apa Itu Ungrounded System?", "id": "Netral Tidak Terhubung Tanah." },
  { "en": "Kelebihan Ungrounded System Adalah?", "id": "Tetap Jalan Saat Gangguan Tanah." },
  { "en": "Kekurangan Ungrounded System Adalah?", "id": "Tegangan Lebih Transien Sangat Tinggi." },
  { "en": "Apa Itu Zigzag Transformer Grounding?", "id": "Membuat Titik Netral Sistem Delta." },
  { "en": "Apa Itu Earthing Transformer?", "id": "Trafo Penbumian Khusus." },
  { "en": "Apa Itu Battery Coulomb Counting?", "id": "Menghitung Arus Keluar Masuk." },
  { "en": "Apa Kelemahan Coulomb Counting?", "id": "Error Akumulatif Seiring Waktu." },
  { "en": "Apa Itu OCV (Open Circuit Voltage) Baterai?", "id": "Tegangan Saat Tidak Ada Beban." },
  { "en": "Hubungan OCV Dan SOC Adalah?", "id": "OCV Turun Jika SOC Turun." },
  { "en": "Apa Itu Battery Impedance Spectroscopy?", "id": "Analisis Kondisi Internal Baterai AC." },
  { "en": "Apa Itu SoH (State Of Health) Baterai?", "id": "Sisa Kapasitas Dibanding Baru." },
  { "en": "Apa Itu Second Life Battery?", "id": "Baterai Bekas EV Untuk ESS." },
  { "en": "Apa Itu ESS (Energy Storage System)?", "id": "Sistem Penyimpanan Energi Skala Besar." },
  { "en": "Apa Itu BESS (Battery Energy Storage System)?", "id": "ESS Menggunakan Baterai." },
  { "en": "Apa Itu Flow Battery?", "id": "Baterai Elektrolit Cair Tangki Luar." },
  { "en": "Kelebihan Flow Battery Adalah?", "id": "Kapasitas Mudah Ditambah Tangki." },
  { "en": "Apa Itu Vanadium Redox Flow Battery?", "id": "Jenis Flow Battery Paling Umum." },
  { "en": "Apa Itu Sodium Sulfur Battery?", "id": "Baterai Suhu Tinggi Skala Grid." },
  { "en": "Apa Itu Flywheel Energy Storage?", "id": "Penyimpanan Energi Kinetik Putaran." },
  { "en": "Apa Itu CAES (Compressed Air Energy Storage)?", "id": "Penyimpanan Udara Bertekanan Bawah Tanah." },
  { "en": "Apa Itu SMES (Superconducting Magnetic Energy Storage)?", "id": "Simpan Energi Di Medan Magnet." },
  { "en": "Apa Itu Fuel Cell?", "id": "Pembangkit Listrik Kimia Hidrogen." },
  { "en": "Apa Itu PEM Fuel Cell?", "id": "Proton Exchange Membrane Fuel Cell." },
  { "en": "Output Sampingan Fuel Cell Adalah?", "id": "Air Murni Dan Panas." },
  { "en": "Apa Itu Electrolyzer?", "id": "Pemecah Air Jadi Hidrogen Oksigen." },
  { "en": "Apa Itu Green Hydrogen?", "id": "Hidrogen Dari Energi Terbarukan." },
  { "en": "Apa Itu Blue Hydrogen?", "id": "Hidrogen Dari Gas Alam Ditangkap." },
  { "en": "Apa Itu Grey Hydrogen?", "id": "Hidrogen Dari Gas Alam Biasa." },
  { "en": "Apa Itu Stack Fuel Cell?", "id": "Tumpukan Sel Seri Tegangan Tinggi." },
  { "en": "Apa Itu Balance Of Plant (BOP)?", "id": "Sistem Pendukung Utama Pembangkit." },
  { "en": "Apa Itu Heat Rate Pembangkit?", "id": "Efisiensi Konversi Bahan Bakar." },
  { "en": "Semakin Rendah Heat Rate Maka?", "id": "Pembangkit Semakin Efisien." },
  { "en": "Apa Itu Capacity Factor Pembangkit?", "id": "Rasio Output Rata Rata Maksimum." },
  { "en": "Capacity Factor PLTS Biasanya?", "id": "15 Sampai 25 Persen." },
  { "en": "Capacity Factor PLTU Biasanya?", "id": "60 Sampai 80 Persen." },
  { "en": "Apa Itu LCOE (Levelized Cost Of Energy)?", "id": "Biaya Rata Rata Listrik Seumur Hidup." },
  { "en": "Apa Itu Power Purchase Agreement (PPA)?", "id": "Kontrak Jual Beli Listrik." },
  { "en": "Apa Itu Feed In Tariff?", "id": "Harga Jual Listrik Ke Grid." },
  { "en": "Apa Itu Net Metering?", "id": "Tagihan Selisih Ekspor Impor Listrik." },
  { "en": "Apa Itu Renewable Energy Certificate (REC)?", "id": "Sertifikat Bukti Energi Hijau." },
  { "en": "Apa Itu Carbon Credit?", "id": "Izin Emisi Karbon Yang Diperdagangkan." },
  { "en": "Apa Itu Carbon Footprint?", "id": "Jejak Emisi Karbon Total." },
  { "en": "Apa Itu ESG (Environmental Social Governance)?", "id": "Standar Keberlanjutan Perusahaan." },
  { "en": "Apa Itu Green Data Center?", "id": "Pusat Data Hemat Energi Hijau." },
  { "en": "Apa Itu PUE (Power Usage Effectiveness)?", "id": "Rasio Daya Total Dan IT." },
  { "en": "Nilai PUE Ideal Adalah?", "id": "Mendekati Angka 1,0." },
  { "en": "Apa Itu Cooling Aisle Containment?", "id": "Mengurung Lorong Dingin Server." },
  { "en": "Apa Itu Hot Aisle Containment?", "id": "Mengurung Lorong Panas Server." },
  { "en": "Apa Itu CRAC Unit?", "id": "Computer Room Air Conditioning." },
  { "en": "Apa Itu CRAH Unit?", "id": "Computer Room Air Handler." },
  { "en": "Apa Itu Free Cooling Data Center?", "id": "Pendinginan Udara Luar Tanpa Kompresor." },
  { "en": "Apa Itu Liquid Immersion Cooling?", "id": "Server Dicelup Cairan Dielektrik." },
  { "en": "Cairan Immersion Cooling Bersifat?", "id": "Isolator Listrik Dan Penghantar Panas." },
  { "en": "Apa Itu Raised Floor?", "id": "Lantai Panggung Jalur Kabel Angin." },
  { "en": "Apa Itu Rack Unit (U) Standar?", "id": "1,75 Inci Atau 44,45 mm." },
  { "en": "Apa Itu Zero U PDU?", "id": "PDU Vertikal Di Samping Rak." },
  { "en": "Apa Itu KVM Switch?", "id": "Keyboard Video Mouse Switch." },
  { "en": "Apa Itu IPMI (Intelligent Platform Management)?", "id": "Manajemen Server Jarak Jauh Hardware." },
  { "en": "Apa Itu BMC (Baseboard Management Controller)?", "id": "Chip Pengendali IPMI Di Motherboard." },
  { "en": "Apa Itu SNMP Trap?", "id": "Pesan Notifikasi Error Jaringan." },
  { "en": "Apa Itu MIB (Management Information Base)?", "id": "Struktur Database SNMP." },
  { "en": "Apa Itu OID (Object Identifier)?", "id": "Alamat Unik Variabel SNMP." },
  { "en": "Apa Itu Syslog Protocol?", "id": "Standar Pengiriman Log Pesan." },
  { "en": "Apa Itu Network Tap?", "id": "Alat Sadap Trafik Jaringan Fisik." },
  { "en": "Apa Itu Port Mirroring (SPAN)?", "id": "Menyalin Trafik Switch Ke Port Lain." },
  { "en": "Apa Itu Deep Packet Inspection (DPI)?", "id": "Analisis Isi Paket Data Detail." },
  { "en": "Apa Itu Kabel N2XSEBY?", "id": "Kabel Tanah Tegangan Menengah Armor." },
  { "en": "Apa Itu Kabel NA2XSY?", "id": "Kabel Aluminium Tegangan Menengah XLPE." },
  { "en": "Apa Fungsi Lapisan Semikonduktor Kabel TM?", "id": "Meratakan Medan Listrik Isolasi." },
  { "en": "Apa Itu Water Blocking Tape Kabel?", "id": "Pita Penahan Rembesan Air." },
  { "en": "Apa Itu Rip Cord Pada Kabel?", "id": "Benang Pembelek Jaket Kabel." },
  { "en": "Apa Itu Filler Pada Kabel Multi Core?", "id": "Pengisi Celah Agar Kabel Bulat." },
  { "en": "Bahan Filler Kabel Biasanya Adalah?", "id": "Serat Goni Atau Plastik PP." },
  { "en": "Apa Itu Konduktor Milliken?", "id": "Konduktor Segmen Untuk Skin Effect." },
  { "en": "Apa Itu Kabel ACSR Hawk?", "id": "Nama Kode Ukuran Kabel Transmisi." },
  { "en": "Apa Itu Kabel ACSR Drake?", "id": "Kabel Transmisi Kapasitas Besar." },
  { "en": "Apa Itu Tahanan Jenis Tanah Rho?", "id": "Resistivitas Spesifik Tanah." },
  { "en": "Tanah Rawa Memiliki Tahanan Jenis?", "id": "Sangat Rendah." },
  { "en": "Tanah Berbatu Memiliki Tahanan Jenis?", "id": "Sangat Tinggi." },
  { "en": "Apa Itu GEM (Ground Enhancement Material)?", "id": "Semen Konduktif Penurun Resistansi." },
  { "en": "Apa Itu Counterpoise Grounding?", "id": "Kawat Tanah Horizontal Kaki Tower." },
  { "en": "Apa Itu Arcing Horn Isolator?", "id": "Tanduk Logam Pelindung Petir." },
  { "en": "Apa Itu Spacer Damper SUTET?", "id": "Pemisah Kabel Dan Peredam Getar." },
  { "en": "Apa Itu Stockbridge Damper?", "id": "Peredam Getaran Angin Aeolian." },
  { "en": "Apa Itu Armour Rod?", "id": "Lilitan Pelindung Kabel Di Klem." },
  { "en": "Apa Itu Vibration Recorder?", "id": "Alat Rekam Getaran Kabel Transmisi." },
  { "en": "Apa Itu Thermovision Camera?", "id": "Kamera Deteksi Panas Sambungan." },
  { "en": "Apa Itu Corona Camera (Daycor)?", "id": "Kamera Deteksi Sinar UV Korona." },
  { "en": "Apa Itu RIV (Radio Interference Voltage)?", "id": "Gangguan Radio Akibat Korona." },
  { "en": "Apa Itu TVI (Television Interference)?", "id": "Gangguan Sinyal TV Akibat Listrik." },
  { "en": "Apa Itu EMI Filter Power Line?", "id": "Penyaring Noise Jala Jala." },
  { "en": "Apa Itu Feedthrough Capacitor?", "id": "Kapasitor Tembus Dinding Shielding." },
  { "en": "Apa Itu Shielding Gasket?", "id": "Karet Konduktif Penutup Celah." },
  { "en": "Apa Itu Faraday Cage Ruangan?", "id": "Ruangan Kedap Gelombang Elektromagnetik." },
  { "en": "Apa Itu Anechoic Chamber RF?", "id": "Ruang Uji Antena Tanpa Pantulan." },
  { "en": "Bahan Penyerap RF Berbentuk?", "id": "Piramida Busa Karbon." },
  { "en": "Apa Itu Antena Helix?", "id": "Antena Spiral Polarisasi Melingkar." },
  { "en": "Apa Itu Antena Microstrip Patch?", "id": "Antena Cetak Pada PCB." },
  { "en": "Apa Itu Antena Slot?", "id": "Antena Lubang Pada Waveguide." },
  { "en": "Apa Itu Antena Horn?", "id": "Antena Corong Microwave." },
  { "en": "Apa Itu Antena Parabola Offset?", "id": "Fokus Sinyal Tidak Di Tengah." },
  { "en": "Apa Itu LNB (Low Noise Block)?", "id": "Penerima Sinyal Satelit Di Dish." },
  { "en": "Apa Itu BUC (Block Up Converter)?", "id": "Pengirim Sinyal Ke Satelit." },
  { "en": "Apa Itu Transponder Satelit?", "id": "Pengulang Sinyal Di Angkasa." },
  { "en": "Apa Itu VSAT (Very Small Aperture Terminal)?", "id": "Terminal Satelit Ukuran Kecil." },
  { "en": "Apa Itu Link Budget Satelit?", "id": "Perhitungan Daya Kirim Terima." },
  { "en": "Apa Itu Azimuth Pointing?", "id": "Arah Horizontal Antena." },
  { "en": "Apa Itu Elevation Pointing?", "id": "Sudut Dongak Vertikal Antena." },
  { "en": "Apa Itu Polarization Skew?", "id": "Kemiringan Sudut Polarisasi Sinyal." },
  { "en": "Apa Itu Beacon Signal?", "id": "Sinyal Referensi Penjejak Satelit." },
  { "en": "Apa Itu Building Management System (BMS)?", "id": "Sistem Otomasi Gedung Terpusat." },
  { "en": "Apa Itu DDC Controller?", "id": "Direct Digital Control Gedung." },
  { "en": "Apa Itu VAV Box (Variable Air Volume)?", "id": "Pengatur Debit Udara AC." },
  { "en": "Apa Itu Chiller Plant Manager?", "id": "Sistem Kontrol Pendingin Gedung." },
  { "en": "Apa Itu AHU (Air Handling Unit)?", "id": "Unit Penanganan Udara Sentral." },
  { "en": "Apa Itu FCU (Fan Coil Unit)?", "id": "Unit Pendingin Ruangan Kecil." },
  { "en": "Apa Itu Damper Actuator?", "id": "Motor Penggerak Katup Udara." },
  { "en": "Apa Itu CO2 Sensor Gedung?", "id": "Sensor Kualitas Udara Ventilasi." },
  { "en": "Apa Itu Occupancy Sensor?", "id": "Deteksi Kehadiran Orang." },
  { "en": "Apa Itu Lux Sensor Gedung?", "id": "Sensor Cahaya Siang Hari." },
  { "en": "Apa Itu Daylight Harvesting?", "id": "Redupkan Lampu Saat Ada Matahari." },
  { "en": "Apa Itu Protokol BACnet?", "id": "Standar Komunikasi Otomasi Gedung." },
  { "en": "Apa Itu Protokol LonWorks?", "id": "Jaringan Kontrol Gedung Terdistribusi." },
  { "en": "Apa Itu KNX Bus?", "id": "Standar Otomasi Rumah Eropa." },
  { "en": "Kabel KNX Standar Berwarna?", "id": "Hijau." },
  { "en": "Apa Itu Kabel Belden 8760?", "id": "Kabel Audio Kontrol Shielded." },
  { "en": "Apa Itu Kabel Belden 9842?", "id": "Kabel Data RS485 2 Pair." },
  { "en": "Apa Itu Plenum Rated Cable?", "id": "Kabel Tahan Api Ruang Plafon." },
  { "en": "Apa Itu Riser Rated Cable?", "id": "Kabel Jalur Vertikal Gedung." },
  { "en": "Apa Itu Structured Cabling?", "id": "Sistem Kabel Data Terstandar." },
  { "en": "Apa Itu Patch Panel?", "id": "Terminal Sambungan Kabel Rak." },
  { "en": "Apa Itu Keystone Jack?", "id": "Modul Lubang Soket LAN." },
  { "en": "Apa Itu Punch Down Tool?", "id": "Alat Tekan Kabel Ke Jack." },
  { "en": "Apa Itu Fluke Cable Certifier?", "id": "Alat Uji Standar Kabel LAN." },
  { "en": "Apa Itu NEXT (Near End Crosstalk)?", "id": "Gangguan Sinyal Ujung Dekat." },
  { "en": "Apa Itu FEXT (Far End Crosstalk)?", "id": "Gangguan Sinyal Ujung Jauh." },
  { "en": "Apa Itu Attenuation Loss?", "id": "Pelemahan Sinyal Sepanjang Kabel." },
  { "en": "Apa Itu Return Loss Kabel LAN?", "id": "Pantulan Sinyal Akibat Cacat." },
  { "en": "Apa Itu PoE Injector?", "id": "Penyuntik Daya Ke Kabel LAN." },
  { "en": "Apa Itu PoE Splitter?", "id": "Pemisah Daya Dari Kabel LAN." },
  { "en": "Standar PoE 802.3af Dayanya?", "id": "Maksimal 15,4 Watt." },
  { "en": "Standar PoE+ 802.3at Dayanya?", "id": "Maksimal 30 Watt." },
  { "en": "Standar PoE++ 802.3bt Dayanya?", "id": "Bisa Sampai 100 Watt." },
  { "en": "Apa Itu Midspan PoE?", "id": "Injector Di Antara Switch Device." },
  { "en": "Apa Itu Endspan PoE?", "id": "Switch Yang Sudah Ada PoE." },
  { "en": "Apa Itu Fiber Optic OTDR Trace?", "id": "Grafik Hasil Ukur OTDR." },
  { "en": "Apa Itu Event Dead Zone?", "id": "Jarak Buta OTDR Setelah Konektor." },
  { "en": "Apa Itu Launch Cable (Dummy Fiber)?", "id": "Kabel Awal Sebelum Pengukuran." },
  { "en": "Fungsi Launch Cable OTDR?", "id": "Mengukur Konektor Pertama Akurat." },
  { "en": "Apa Itu Index Of Refraction (IOR)?", "id": "Indeks Bias Kaca Fiber." },
  { "en": "Salah Setting IOR Menyebabkan?", "id": "Salah Hitung Jarak Kabel." },
  { "en": "Apa Itu Macro Bend Loss?", "id": "Rugi Cahaya Tekukan Tajam." },
  { "en": "Apa Itu Splice Protector (Sleeve)?", "id": "Pelindung Sambungan Las Fiber." },
  { "en": "Apa Itu Heat Shrink Sleeve Fiber?", "id": "Plastik Bakar Dengan Besi Penguat." },
  { "en": "Apa Itu Alcohol Dispenser?", "id": "Botol Tekan Cairan Alkohol." },
  { "en": "Apa Itu Kimwipes?", "id": "Tisu Bebas Debu Fiber Optik." },
  { "en": "Apa Itu Kevlar Scissor?", "id": "Gunting Pemotong Serat Kevlar." },
  { "en": "Apa Itu Loose Tube Fiber?", "id": "Kabel Fiber Gel Dalam Pipa." },
  { "en": "Apa Itu Tight Buffer Fiber?", "id": "Kabel Fiber Lapisan Melekat." },
  { "en": "Kabel Indoor Biasanya Tipe?", "id": "Tight Buffer." },
  { "en": "Kabel Outdoor Biasanya Tipe?", "id": "Loose Tube." },
  { "en": "Apa Itu Armored Fiber Cable?", "id": "Kabel Fiber Pelindung Baja." },
  { "en": "Fungsi Armor Kabel Fiber?", "id": "Anti Gigitan Tikus." },
  { "en": "Apa Itu Breakout Cable?", "id": "Kabel Fiber Cabang Mandiri." },
  { "en": "Apa Itu Hukum Paschen?", "id": "Tegangan Tembus Gas Tergantung Tekanan." },
  { "en": "Apa Itu Streamer Discharge?", "id": "Awal Mula Terjadinya Loncat Api." },
  { "en": "Apa Itu Leader Discharge?", "id": "Kanal Ionisasi Lanjutan Setelah Streamer." },
  { "en": "Apa Itu Return Stroke Petir?", "id": "Sambaran Balik Cahaya Paling Terang." },
  { "en": "Apa Itu Keraunic Level?", "id": "Jumlah Hari Guntur Per Tahun." },
  { "en": "Apa Itu Isokeraunic Map?", "id": "Peta Tingkat Intensitas Petir." },
  { "en": "Apa Itu BIL (Basic Impulse Level)?", "id": "Ketahanan Peralatan Terhadap Petir." },
  { "en": "Apa Itu Insulation Coordination?", "id": "Pemilihan Tingkat Isolasi Yang Tepat." },
  { "en": "Apa Itu Arrester Residual Voltage?", "id": "Tegangan Tersisa Saat Arrester Bekerja." },
  { "en": "Apa Itu MCOV Arrester?", "id": "Tegangan Operasi Kontinyu Maksimal." },
  { "en": "Kepanjangan MCOV Adalah?", "id": "Maximum Continuous Operating Voltage." },
  { "en": "Apa Itu Eye Diagram Sinyal?", "id": "Visualisasi Kualitas Sinyal Digital." },
  { "en": "Mata Eye Diagram Terbuka Lebar Artinya?", "id": "Sinyal Bersih Sedikit Noise." },
  { "en": "Mata Eye Diagram Tertutup Artinya?", "id": "Banyak Noise Dan Jitter." },
  { "en": "Apa Itu Jitter Clock?", "id": "Ketidakstabilan Waktu Sinyal Periodik." },
  { "en": "Apa Itu Setup Time Violation?", "id": "Data Datang Terlambat Sebelum Clock." },
  { "en": "Apa Itu Hold Time Violation?", "id": "Data Berubah Terlalu Cepat." },
  { "en": "Apa Itu PCB Trace Impedance?", "id": "Impedansi Jalur Tembaga PCB." },
  { "en": "Impedansi Jalur USB D+ D-?", "id": "90 Ohm Diferensial." },
  { "en": "Impedansi Jalur Ethernet Pair?", "id": "100 Ohm Diferensial." },
  { "en": "Impedansi Jalur Antena RF?", "id": "50 Ohm Single Ended." },
  { "en": "Apa Itu Microstrip Line?", "id": "Jalur PCB Di Lapisan Luar." },
  { "en": "Apa Itu Stripline PCB?", "id": "Jalur PCB Di Lapisan Dalam." },
  { "en": "Apa Itu Crosstalk NEXT?", "id": "Gangguan Sinyal Ujung Dekat." },
  { "en": "Apa Itu Crosstalk FEXT?", "id": "Gangguan Sinyal Ujung Jauh." },
  { "en": "Apa Itu Point Of Common Coupling (PCC)?", "id": "Titik Pertemuan Pelanggan Dan PLN." },
  { "en": "Apa Itu Total Demand Distortion (TDD)?", "id": "Distorsi Harmonisa Arus Beban Puncak." },
  { "en": "Apa Beda THD Dan TDD?", "id": "TDD Mengacu Pada Beban Maksimum." },
  { "en": "Apa Itu K-Factor 13?", "id": "Trafo Tahan Harmonisa Beban Komputer." },
  { "en": "Apa Itu K-Factor 20?", "id": "Trafo Tahan Harmonisa Data Center." },
  { "en": "Apa Itu Derating Trafo?", "id": "Menurunkan Kapasitas Akibat Harmonisa." },
  { "en": "Apa Itu Skin Effect Factor?", "id": "Peningkatan Resistansi Akibat Frekuensi." },
  { "en": "Apa Itu Proximity Effect Factor?", "id": "Peningkatan Resistansi Akibat Kabel Tetangga." },
  { "en": "Apa Itu Triplen Harmonics?", "id": "Harmonisa Kelipatan Tiga." },
  { "en": "Triplen Harmonics Menyebabkan Panas Di?", "id": "Kabel Netral Dan Trafo Delta." },
  { "en": "Apa Itu Zero Sequence Impedance?", "id": "Impedansi Saat Gangguan Tanah." },
  { "en": "Apa Itu Positive Sequence Impedance?", "id": "Impedansi Saat Operasi Normal." },
  { "en": "Apa Itu Subtransient Reactance Xd''?", "id": "Reaktansi Generator Saat Hubung Singkat." },
  { "en": "Apa Itu Transient Reactance Xd'?", "id": "Reaktansi Generator Beberapa Siklus Awal." },
  { "en": "Apa Itu Synchronous Reactance Xd?", "id": "Reaktansi Generator Saat Stabil." },
  { "en": "Arus Hubung Singkat Terbesar Ditentukan Oleh?", "id": "Subtransient Reactance." },
  { "en": "Apa Itu CT Saturation Curve?", "id": "Grafik Batas Kejenuhan Trafo Arus." },
  { "en": "Apa Itu Knee Point Voltage?", "id": "Titik CT Mulai Tidak Linier." },
  { "en": "Apa Itu Remanence Flux CT?", "id": "Sisa Magnetisme Di Inti CT." },
  { "en": "Bahaya Remanence Flux Adalah?", "id": "CT Cepat Jenuh Saat Gangguan." },
  { "en": "Cara Menghilangkan Remanence Flux CT?", "id": "Demagnetisasi Inti Besi." },
  { "en": "Apa Itu Relay Piloting Wire?", "id": "Kabel Kontrol Proteksi Diferensial." },
  { "en": "Apa Itu Fiber Optic Current Sensor?", "id": "Sensor Arus Menggunakan Cahaya." },
  { "en": "Efek Faraday Pada Fiber Optik?", "id": "Polarisasi Cahaya Berubah Karena Magnet." },
  { "en": "Apa Itu Rogowski Coil Integrator?", "id": "Pengubah Sinyal Rogowski Jadi Tegangan." },
  { "en": "Apa Itu CVT Ferroresonance?", "id": "Osilasi Tegangan Pada Trafo Kapasitif." },
  { "en": "Fungsi FSC (Ferroresonance Suppression Circuit)?", "id": "Meredam Osilasi CVT." },
  { "en": "Apa Itu Battery Sulfation Reversal?", "id": "Usaha Mengembalikan Kapasitas Aki." },
  { "en": "Apa Itu Battery Equalizer?", "id": "Penyeimbang Tegangan Baterai Seri." },
  { "en": "Apa Itu Peukert Exponent?", "id": "Konstanta Efisiensi Baterai." },
  { "en": "Nilai Peukert Aki Timbal Adalah?", "id": "1,1 Sampai 1,3." },
  { "en": "Nilai Peukert Baterai Lithium Adalah?", "id": "Mendekati 1,0." },
  { "en": "Apa Itu C-Rate Charging?", "id": "Kecepatan Pengisian Relatif Kapasitas." },
  { "en": "Charging 1C Baterai 100Ah Adalah?", "id": "Arus 100 Ampere." },
  { "en": "Apa Itu Trickle Charging?", "id": "Pengisian Arus Sangat Kecil." },
  { "en": "Tujuan Trickle Charging Adalah?", "id": "Kompensasi Self Discharge." },
  { "en": "Apa Itu Float Voltage 12V Aki?", "id": "13,5 Volt Sampai 13,8 Volt." },
  { "en": "Apa Itu Boost Voltage 12V Aki?", "id": "14,4 Volt Sampai 14,7 Volt." },
  { "en": "Apa Itu BMS Balancing Current?", "id": "Besar Arus Penyeimbang Sel." },
  { "en": "Apa Itu Thermal Fuse Baterai?", "id": "Sekering Putus Saat Panas." },
  { "en": "Apa Itu CID (Current Interrupt Device)?", "id": "Pengaman Tekanan Baterai Lithium." },
  { "en": "Apa Itu PTC Dalam Baterai 18650?", "id": "Resistor Pembatas Arus Panas." },
  { "en": "Apa Itu Tab Welding Baterai?", "id": "Las Titik Plat Nikel." },
  { "en": "Mengapa Tidak Boleh Solder Baterai?", "id": "Panas Merusak Segel Kimia." },
  { "en": "Apa Itu Pure Nickel Strip?", "id": "Plat Nikel Murni Konektor Baterai." },
  { "en": "Apa Itu Nickel Plated Strip?", "id": "Besi Lapis Nikel Murah." },
  { "en": "Cara Tes Nikel Murni Adalah?", "id": "Rendam Air Garam Tidak Karat." },
  { "en": "Apa Itu Busbar Insulation Cover?", "id": "Penutup Sambungan Busbar." },
  { "en": "Kode Warna Resistor 4 Gelang?", "id": "2 Angka 1 Pengali Toleransi." },
  { "en": "Kode Warna Resistor 5 Gelang?", "id": "3 Angka 1 Pengali Toleransi." },
  { "en": "Resistor Coklat Hitam Hitam Emas?", "id": "10 Ohm Toleransi 5 Persen." },
  { "en": "Resistor Coklat Hitam Oranye Emas?", "id": "10 Kilo Ohm." },
  { "en": "Resistor Coklat Hitam Hijau Emas?", "id": "1 Mega Ohm." },
  { "en": "Resistor Merah Merah Merah Emas?", "id": "2,2 Kilo Ohm." },
  { "en": "Resistor Kuning Ungu Merah Emas?", "id": "4,7 Kilo Ohm." },
  { "en": "Resistor Hijau Biru Coklat Emas?", "id": "560 Ohm." },
  { "en": "Apa Itu E-Series Resistor?", "id": "Standar Nilai Komponen Elektronik." },
  { "en": "Seri E12 Memiliki Berapa Nilai?", "id": "12 Nilai Per Dekade." },
  { "en": "Seri E24 Memiliki Toleransi?", "id": "5 Persen." },
  { "en": "Seri E96 Memiliki Toleransi?", "id": "1 Persen Presisi." },
  { "en": "Apa Itu TCR Resistor?", "id": "Koefisien Suhu Resistansi." },
  { "en": "Satuan TCR Adalah?", "id": "PPM Per Derajat Celcius." },
  { "en": "Apa Itu Power Rating Resistor?", "id": "Batas Daya Panas Resistor." },
  { "en": "Resistor 1/4 Watt Ukurannya?", "id": "Kecil Standar Elektronik." },
  { "en": "Resistor 5 Watt Biasanya Berbentuk?", "id": "Kotak Keramik Kapur." },
  { "en": "Apa Itu Non Inductive Resistor?", "id": "Resistor Tanpa Lilitan Kawat." },
  { "en": "Kapan Butuh Non Inductive Resistor?", "id": "Aplikasi Frekuensi Tinggi RF." },
  { "en": "Apa Itu Zero Ohm Resistor?", "id": "Jumper Berbentuk Resistor." },
  { "en": "Apa Itu Fuse Resistor?", "id": "Resistor Sekaligus Sekering." },
  { "en": "Apa Itu MELF Resistor?", "id": "Resistor SMD Bentuk Tabung." },
  { "en": "Apa Itu Potensiometer Taper A?", "id": "Logaritmik Untuk Audio." },
  { "en": "Apa Itu Potensiometer Taper B?", "id": "Linier Untuk Pengaturan Umum." },
  { "en": "Apa Itu Program Counter (PC)?", "id": "Penunjuk Alamat Instruksi Selanjutnya." },
  { "en": "Apa Itu Stack Pointer (SP)?", "id": "Penunjuk Alamat Memori Tumpukan." },
  { "en": "Apa Itu Status Register (SREG)?", "id": "Menyimpan Bendera Status Prosesor." },
  { "en": "Apa Itu Instruction Register?", "id": "Menyimpan Kode Instruksi Saat Ini." },
  { "en": "Apa Itu Accumulator Register?", "id": "Tempat Hasil Operasi Aritmatika." },
  { "en": "Apa Itu Interrupt Vector Table?", "id": "Daftar Alamat Fungsi Interupsi." },
  { "en": "Apa Itu ISR (Interrupt Service Routine)?", "id": "Program Yang Dijalankan Saat Interupsi." },
  { "en": "Apa Itu Nested Interrupt?", "id": "Interupsi Di Dalam Interupsi." },
  { "en": "Apa Itu Context Switching?", "id": "Simpan Status Saat Pindah Tugas." },
  { "en": "Apa Itu Harvard Architecture?", "id": "Memori Program Dan Data Terpisah." },
  { "en": "Apa Itu Von Neumann Architecture?", "id": "Memori Program Dan Data Menyatu." },
  { "en": "Apa Itu RISC Processor?", "id": "Reduced Instruction Set Computer." },
  { "en": "Apa Itu CISC Processor?", "id": "Complex Instruction Set Computer." },
  { "en": "Arduino Uno Menggunakan Arsitektur?", "id": "Harvard Architecture." },
  { "en": "Apa Itu Pipelining CPU?", "id": "Eksekusi Instruksi Bertahap Paralel." },
  { "en": "Apa Itu Clock Cycle?", "id": "Satu Denyut Osilator CPU." },
  { "en": "Apa Itu MIPS (Million Instructions Per Second)?", "id": "Kecepatan Eksekusi Instruksi Prosesor." },
  { "en": "Apa Itu Zone 1 Distance Relay?", "id": "Melindungi 80 Persen Saluran Utama." },
  { "en": "Waktu Trip Zone 1 Adalah?", "id": "Seketika Tanpa Tunda Waktu." },
  { "en": "Apa Itu Zone 2 Distance Relay?", "id": "Melindungi 120 Persen Saluran." },
  { "en": "Waktu Trip Zone 2 Adalah?", "id": "Tertunda Sekitar 0,4 Detik." },
  { "en": "Apa Itu Zone 3 Distance Relay?", "id": "Proteksi Cadangan Saluran Tetangga." },
  { "en": "Apa Itu Reverse Reach Zone 4?", "id": "Proteksi Arah Belakang Busbar." },
  { "en": "Apa Itu Power Swing Blocking?", "id": "Mencegah Trip Saat Ayunan Daya." },
  { "en": "Apa Itu Switch On To Fault (SOTF)?", "id": "Trip Seketika Saat Menutup Breaker." },
  { "en": "Apa Itu Teleprotection Scheme?", "id": "Komunikasi Antar Relay Jarak Jauh." },
  { "en": "Apa Itu PUTT Scheme?", "id": "Permissive Underreach Transfer Trip." },
  { "en": "Apa Itu POTT Scheme?", "id": "Permissive Overreach Transfer Trip." },
  { "en": "Apa Itu Blocking Scheme Relay?", "id": "Sinyal Blokir Trip Relay Lawan." },
  { "en": "Apa Itu Current Differential Line?", "id": "Bandingkan Arus Ujung Ke Ujung." },
  { "en": "Media Komunikasi Relay Differential Adalah?", "id": "Fiber Optik." },
  { "en": "Apa Itu Tg (Glass Transition Temperature)?", "id": "Suhu PCB Mulai Lunak." },
  { "en": "Nilai Tg Standar FR4 Adalah?", "id": "130 Sampai 140 Derajat Celcius." },
  { "en": "Apa Itu High Tg PCB?", "id": "PCB Tahan Suhu Di Atas 170." },
  { "en": "Apa Itu Td (Decomposition Temperature)?", "id": "Suhu Material PCB Rusak." },
  { "en": "Apa Itu CTE (Coefficient Thermal Expansion)?", "id": "Tingkat Pemuaian PCB Terhadap Suhu." },
  { "en": "Apa Itu Dielectric Constant (Dk)?", "id": "Kemampuan Menyimpan Medan Listrik." },
  { "en": "Nilai Dk FR4 Pada 1GHz?", "id": "Sekitar 4,2 Sampai 4,5." },
  { "en": "Apa Itu Loss Tangent PCB?", "id": "Faktor Rugi Sinyal Bahan PCB." },
  { "en": "Apa Itu Copper Weight 1oz?", "id": "Tebal Tembaga 35 Mikron." },
  { "en": "Apa Itu Copper Weight 2oz?", "id": "Tebal Tembaga 70 Mikron." },
  { "en": "Kapan Menggunakan Tembaga 2oz?", "id": "Untuk Jalur Arus Besar." },
  { "en": "Apa Itu Peel Strength PCB?", "id": "Kekuatan Lekat Jalur Tembaga." },
  { "en": "Apa Itu Pyranometer?", "id": "Alat Ukur Radiasi Matahari Global." },
  { "en": "Satuan Ukur Pyranometer Adalah?", "id": "Watt Per Meter Persegi." },
  { "en": "Apa Itu Pyrheliometer?", "id": "Alat Ukur Radiasi Matahari Langsung." },
  { "en": "Apa Itu Albedo?", "id": "Pantulan Cahaya Permukaan Bumi." },
  { "en": "Apa Itu Diffuse Radiation?", "id": "Cahaya Matahari Tersebar Awan." },
  { "en": "Apa Itu Direct Normal Irradiance (DNI)?", "id": "Sinar Matahari Tegak Lurus." },
  { "en": "Apa Itu Global Horizontal Irradiance (GHI)?", "id": "Total Radiasi Pada Bidang Datar." },
  { "en": "Apa Itu Anemometer Cup?", "id": "Mangkok Putar Ukur Kecepatan Angin." },
  { "en": "Apa Itu Anemometer Vane?", "id": "Baling Baling Ukur Kecepatan Angin." },
  { "en": "Apa Itu Wind Shear?", "id": "Perbedaan Kecepatan Angin Vertikal." },
  { "en": "Apa Itu Weibull Distribution?", "id": "Statistik Probabilitas Kecepatan Angin." },
  { "en": "Apa Itu Capacity Credit Angin?", "id": "Kontribusi Nyata Pembangkit Angin." },
  { "en": "Apa Itu Wake Effect Turbin?", "id": "Turbulensi Di Belakang Kincir Angin." },
  { "en": "Jarak Antar Turbin Angin Biasanya?", "id": "5 Sampai 7 Kali Diameter." },
  { "en": "Apa Itu Shadow Flicker?", "id": "Bayangan Berkedip Baling Baling." },
  { "en": "Apa Itu Noise Emission Turbin?", "id": "Suara Bising Aerodinamis Baling." },
  { "en": "Apa Itu Yaw Error?", "id": "Kesalahan Sudut Hadap Angin." },
  { "en": "Apa Itu Transistor Darlington NPN?", "id": "Dua NPN Seri Penguatan Tinggi." },
  { "en": "Apa Itu Transistor Sziklai Pair?", "id": "NPN Dan PNP Saling Melengkapi." },
  { "en": "Apa Kelebihan Sziklai Pair?", "id": "Tegangan Bias Lebih Rendah." },
  { "en": "Apa Itu Current Source Circuit?", "id": "Rangkaian Penghasil Arus Konstan." },
  { "en": "Apa Itu Current Sink Circuit?", "id": "Rangkaian Penarik Arus Konstan." },
  { "en": "Apa Itu Widlar Current Source?", "id": "Sumber Arus Kecil Resistor Hemat." },
  { "en": "Apa Itu Voltage Reference IC?", "id": "Chip Penghasil Tegangan Stabil." },
  { "en": "Contoh IC Voltage Reference Adalah?", "id": "TL431." },
  { "en": "Apa Itu Shunt Regulator?", "id": "Regulator Paralel Seperti Zener." },
  { "en": "Apa Itu Series Regulator?", "id": "Regulator Seri Seperti Transistor." },
  { "en": "Apa Itu Dropout Voltage?", "id": "Selisih Tegangan Input Output Minimal." },
  { "en": "Apa Itu Quiescent Current?", "id": "Arus Konsumsi Sendiri Saat Diam." },
  { "en": "Apa Itu Power Supply PSRR?", "id": "Power Supply Rejection Ratio." },
  { "en": "PSRR Tinggi Artinya?", "id": "Tahan Terhadap Noise Input." },
  { "en": "Apa Itu Load Regulation?", "id": "Stabilitas Tegangan Saat Beban Berubah." },
  { "en": "Apa Itu Line Regulation?", "id": "Stabilitas Tegangan Saat Input Berubah." },
  { "en": "Apa Itu Crowbar Protection?", "id": "Korslet Paksa Saat Over Voltage." },
  { "en": "Apa Itu Foldback Limiting?", "id": "Arus Turun Saat Hubung Singkat." },
  { "en": "Apa Itu Hiccough Mode Protection?", "id": "Mati Nyala Berulang Saat Gangguan." },
  { "en": "Apa Itu Soft Start Circuit?", "id": "Mencegah Lonjakan Arus Awal." },
  { "en": "Apa Itu Thermistor NTC Inrush?", "id": "Resistor Panas Pembatas Arus Start." },
  { "en": "Apa Itu EMI Filter Y-Cap?", "id": "Kapasitor Ke Ground." },
  { "en": "Apa Itu EMI Filter X-Cap?", "id": "Kapasitor Antar Fasa Netral." },
  { "en": "Apa Itu Common Mode Choke?", "id": "Induktor Kembar Peredam Noise." },
  { "en": "Apa Itu Differential Mode Choke?", "id": "Induktor Tunggal Peredam Noise." },
  { "en": "Apa Itu Ferrite Bead Chip?", "id": "Komponen SMD Peredam Frekuensi Tinggi." },
  { "en": "Apa Itu Varistor MOV?", "id": "Metal Oxide Varistor." },
  { "en": "Fungsi MOV Adalah?", "id": "Memotong Tegangan Surja Petir." },
  { "en": "Apa Itu GDT (Gas Discharge)?", "id": "Tabung Gas Pelindung Petir." },
  { "en": "Apa Itu TVS Diode?", "id": "Dioda Pelindung Tegangan Transien." },
  { "en": "Apa Itu ESD Protection Diode?", "id": "Pelindung Listrik Statis Input." },
  { "en": "Apa Itu Polyfuse (PTC)?", "id": "Sekering Reset Otomatis." },
  { "en": "Cara Reset Polyfuse Adalah?", "id": "Hilangkan Arus Dan Dinginkan." },
  { "en": "Apa Itu Thermal Cutoff?", "id": "Sekering Suhu Sekali Putus." },
  { "en": "Apa Itu Bimetal Thermostat?", "id": "Sakelar Suhu Logam Ganda." },
  { "en": "Apa Itu Reed Switch?", "id": "Sakelar Magnet Dalam Kaca." },
  { "en": "Apa Itu Hall Effect Switch?", "id": "Sakelar Magnet Semikonduktor." },
  { "en": "Apa Itu Limit Switch?", "id": "Sakelar Pembatas Gerak Mekanik." },
  { "en": "Apa Itu Fuzzy Logic Controller?", "id": "Kendali Logika Samar Mirip Manusia." },
  { "en": "Apa Itu Membership Function?", "id": "Kurva Derajat Keanggotaan Logika Samar." },
  { "en": "Apa Itu Fuzzification?", "id": "Ubah Nilai Tegas Ke Samar." },
  { "en": "Apa Itu Defuzzification?", "id": "Ubah Nilai Samar Ke Tegas." },
  { "en": "Apa Itu Rule Base Fuzzy?", "id": "Aturan Jika Maka If Then." },
  { "en": "Apa Itu Mamdani Inference?", "id": "Metode Logika Samar Paling Umum." },
  { "en": "Apa Itu Sugeno Inference?", "id": "Metode Samar Output Persamaan Linear." },
  { "en": "Apa Itu Artificial Neural Network?", "id": "Jaringan Saraf Tiruan Komputer." },
  { "en": "Apa Itu Hidden Layer ANN?", "id": "Lapisan Proses Antara Input Output." },
  { "en": "Apa Itu Backpropagation?", "id": "Metode Belajar Koreksi Error Mundur." },
  { "en": "Apa Itu Epoch Dalam Neural Network?", "id": "Satu Siklus Pelatihan Data Penuh." },
  { "en": "Apa Itu Genetic Algorithm?", "id": "Optimasi Meniru Evolusi Alam." },
  { "en": "Apa Itu Particle Swarm Optimization?", "id": "Optimasi Meniru Gerak Burung." },
  { "en": "Apa Itu Model Predictive Control (MPC)?", "id": "Kendali Prediksi Masa Depan." },
  { "en": "Apa Itu Adaptive Control?", "id": "Parameter Berubah Sesuai Kondisi." },
  { "en": "Apa Itu Robust Control?", "id": "Tahan Terhadap Gangguan Ketidakpastian." },
  { "en": "Apa Itu Deadbeat Control?", "id": "Mencapai Setpoint Dalam Langkah Terbatas." },
  { "en": "Apa Itu Sliding Mode Control?", "id": "Kendali Struktur Variabel Cepat." },
  { "en": "Apa Itu H-Infinity Control?", "id": "Minimalkan Dampak Gangguan Terburuk." },
  { "en": "Apa Itu Gain Scheduling?", "id": "Ubah Gain Sesuai Titik Operasi." },
  { "en": "Apa Itu CHAdeMO Protocol?", "id": "Standar Charging DC Jepang CAN." },
  { "en": "Apa Itu CCS Protocol?", "id": "Standar Charging DC Eropa PLC." },
  { "en": "Apa Itu GB/T Charging?", "id": "Standar Charging China CAN Bus." },
  { "en": "Apa Itu Tesla Supercharger?", "id": "Sistem Charging Eksklusif Tesla." },
  { "en": "Apa Itu Megawatt Charging System (MCS)?", "id": "Charging Truk Listrik Daya Besar." },
  { "en": "Apa Itu Plug And Charge?", "id": "Otentikasi Otomatis Tanpa Kartu." },
  { "en": "Apa Itu ISO 15118?", "id": "Standar Komunikasi Kendaraan Ke Grid." },
  { "en": "Apa Itu OCPP (Open Charge Point Protocol)?", "id": "Protokol Manajemen Stasiun Pengisian." },
  { "en": "Apa Itu OCPI (Open Charge Point Interface)?", "id": "Roaming Antar Penyedia Charging." },
  { "en": "Apa Itu V2G (Vehicle To Grid)?", "id": "Mobil Kirim Listrik Ke Jaringan." },
  { "en": "Apa Itu V2L (Vehicle To Load)?", "id": "Mobil Jadi Sumber Listrik AC." },
  { "en": "Apa Itu V2H (Vehicle To Home)?", "id": "Mobil Suplai Rumah Saat Padam." },
  { "en": "Apa Itu Smart Charging?", "id": "Mengatur Daya Sesuai Beban Grid." },
  { "en": "Apa Itu Wireless EV Charging?", "id": "Pengisian Induktif Tanpa Kabel." },
  { "en": "Apa Itu Battery Swapping?", "id": "Ganti Baterai Kosong Dengan Penuh." },
  { "en": "Apa Itu Range Anxiety?", "id": "Kecemasan Baterai Habis Di Jalan." },
  { "en": "Apa Itu Regenerative Braking Efficiency?", "id": "Persen Energi Kembali Ke Baterai." },
  { "en": "Apa Itu One Pedal Driving?", "id": "Mengerem Dengan Melepas Gas." },
  { "en": "Apa Itu Battery Thermal Management?", "id": "Sistem Pendingin Pemanas Baterai." },
  { "en": "Apa Itu Liquid Cooled Charging Cable?", "id": "Kabel Charger Dingin Arus Besar." },
  { "en": "Apa Itu Busbar Differential Protection?", "id": "Proteksi Hubung Singkat Di Busbar." },
  { "en": "Apa Itu High Impedance Busbar Protection?", "id": "Stabil Saat CT Jenuh Eksternal." },
  { "en": "Apa Itu Low Impedance Busbar Protection?", "id": "Menggunakan Algoritma Digital Cepat." },
  { "en": "Apa Itu Check Zone Busbar?", "id": "Kriteria Tambahan Sebelum Trip." },
  { "en": "Apa Itu Circuit Breaker Failure (CBF)?", "id": "Breaker Gagal Buka Saat Trip." },
  { "en": "Apa Itu Pole Discrepancy Relay?", "id": "Posisi Kontak Breaker Tidak Sama." },
  { "en": "Apa Itu Stub Protection?", "id": "Proteksi Jalur Antara CT Breaker." },
  { "en": "Apa Itu End Fault Protection?", "id": "Gangguan Di Zona Mati Breaker." },
  { "en": "Apa Itu Intertrip Signal?", "id": "Kirim Trip Ke Ujung Lain." },
  { "en": "Apa Itu Transfer Trip?", "id": "Memutus Breaker Jarak Jauh." },
  { "en": "Apa Itu Direct Transfer Trip (DTT)?", "id": "Trip Langsung Tanpa Syarat." },
  { "en": "Apa Itu Permissive Transfer Trip?", "id": "Trip Jika Kedua Sisi Setuju." },
  { "en": "Apa Itu Wire Bonding Chip?", "id": "Menyambung Chip Ke Kaki Luar." },
  { "en": "Bahan Kawat Wire Bonding Adalah?", "id": "Emas Atau Aluminium Sangat Halus." },
  { "en": "Apa Itu Die Attach?", "id": "Menempelkan Chip Ke Leadframe." },
  { "en": "Apa Itu Encapsulation IC?", "id": "Membungkus Chip Dengan Resin Hitam." },
  { "en": "Apa Itu Leadframe?", "id": "Kerangka Kaki Logam IC." },
  { "en": "Apa Itu Wafer Dicing?", "id": "Memotong Wafer Jadi Chip Satuan." },
  { "en": "Apa Itu Clean Room Class 100?", "id": "Sangat Bersih Debu Terkontrol Ketat." },
  { "en": "Apa Itu ESD Control Floor?", "id": "Lantai Konduktif Buang Statis." },
  { "en": "Apa Itu Solder Mask Green Oil?", "id": "Cat Hijau Pelindung Tembaga PCB." },
  { "en": "Apa Itu Silkscreen Legend?", "id": "Tulisan Putih Di Atas PCB." },
  { "en": "Apa Itu Surface Finish ENIG?", "id": "Emas Kimia Tanpa Listrik." },
  { "en": "Apa Itu Surface Finish HASL?", "id": "Timah Panas Diratakan Udara." },
  { "en": "Apa Itu Surface Finish OSP?", "id": "Pelapis Organik Tipis Murah." },
  { "en": "Apa Itu Multilayer PCB Pressing?", "id": "Menekan Lapisan PCB Jadi Satu." },
  { "en": "Apa Itu Prepreg Material?", "id": "Lem Serat Kaca Antar Lapisan." },
  { "en": "Apa Itu Core Material PCB?", "id": "Lapisan Keras Tembaga Dua Sisi." },
  { "en": "Apa Itu Microvia PCB?", "id": "Lubang Via Sangat Kecil Laser." },
  { "en": "Apa Itu HDI PCB?", "id": "High Density Interconnect PCB." },
  { "en": "Apa Itu Dissipation Factor Tan Delta?", "id": "Ukuran Rugi Energi Isolator." },
  { "en": "Kenaikan Tan Delta Menandakan?", "id": "Isolasi Basah Atau Kotor." },
  { "en": "Apa Itu Polarization Index (PI)?", "id": "Rasio Megger 10 Menit 1 Menit." },
  { "en": "Nilai PI Di Atas 2 Artinya?", "id": "Isolasi Kering Dan Bagus." },
  { "en": "Apa Itu Dielectric Absorption Ratio (DAR)?", "id": "Rasio Megger 60 Detik 30 Detik." },
  { "en": "Apa Itu Step Voltage Test?", "id": "Uji Tegangan Bertingkat Deteksi Retak." },
  { "en": "Apa Itu Ramp Voltage Test?", "id": "Tegangan Naik Linier Halus." },
  { "en": "Apa Itu Partial Discharge Inception Voltage?", "id": "Tegangan Mulai Muncul PD." },
  { "en": "Apa Itu Partial Discharge Extinction Voltage?", "id": "Tegangan PD Berhenti Muncul." },
  { "en": "Apa Itu VLF Cable Testing?", "id": "Uji Kabel Frekuensi 0,1 Hz." },
  { "en": "Mengapa VLF Lebih Efektif?", "id": "Menemukan Water Treeing Pada XLPE." },
  { "en": "Apa Itu Tan Delta VLF?", "id": "Diagnosa Kondisi Keseluruhan Kabel." },
  { "en": "Apa Itu Monitored Withstand Test?", "id": "Uji Tahan Pantau PD Tan Delta." },
  { "en": "Apa Itu Frequency Response Analysis (SFRA)?", "id": "Deteksi Pergeseran Mekanik Lilitan Trafo." },
  { "en": "Grafik SFRA Berubah Artinya?", "id": "Lilitan Trafo Berubah Bentuk." },
  { "en": "Apa Itu Recovery Voltage Measurement (RVM)?", "id": "Uji Kelembaban Kertas Trafo." },
  { "en": "Apa Itu FDS (Frequency Domain Spectroscopy)?", "id": "Uji Dielektrik Rentang Frekuensi." },
  { "en": "Apa Itu DIRANA Test?", "id": "Alat Ukur Kadar Air Isolasi." },
  { "en": "Apa Itu Contact Resistance Test?", "id": "Ukur Hambatan Kontak Breaker." },
  { "en": "Satuan Contact Resistance Adalah?", "id": "Mikro Ohm." },
  { "en": "Apa Itu DRM (Dynamic Resistance Measurement)?", "id": "Rekam Hambatan Kontak Saat Gerak." },
  { "en": "DRM Digunakan Untuk Analisis?", "id": "Kondisi Arcing Contact Breaker." },
  { "en": "Apa Itu Timing Test Breaker?", "id": "Ukur Kecepatan Buka Tutup Kontak." },
  { "en": "Apa Itu Motion Analysis Breaker?", "id": "Ukur Jarak Dan Kecepatan Travel." },
  { "en": "Apa Itu Coil Current Signature?", "id": "Grafik Arus Koil Saat Operasi." },
  { "en": "Apa Itu Vacuum Bottle Test?", "id": "Uji Kevakuman Tabung Breaker VCB." },
  { "en": "Apa Itu Vidar Test?", "id": "Alat Uji Botol Vakum DC." },
  { "en": "Apa Itu SF6 Purity Test?", "id": "Cek Kemurnian Gas SF6." },
  { "en": "Apa Itu SF6 Decomposition Product?", "id": "Zat Racun Akibat Busur Api." },
  { "en": "Apa Itu Dew Point SF6?", "id": "Titik Embun Uap Air Gas." },
  { "en": "Apa Itu Protokol CoAP?", "id": "Protokol Web Ringan Untuk IoT." },
  { "en": "Apa Itu Protokol AMQP?", "id": "Antrian Pesan Lanjut Untuk Enterprise." },
  { "en": "Apa Itu LwM2M Protocol?", "id": "Manajemen Perangkat Ringan IoT." },
  { "en": "Apa Itu LoRaWAN Class A?", "id": "Hemat Baterai Kirim Data Jarang." },
  { "en": "Apa Itu LoRaWAN Class C?", "id": "Selalu Dengar Boros Baterai." },
  { "en": "Apa Itu Sigfox Network?", "id": "Jaringan IoT Ultra Narrow Band." },
  { "en": "Apa Itu NB-IoT?", "id": "Narrow Band IoT Seluler." },
  { "en": "Apa Itu LTE-M?", "id": "Long Term Evolution Machine Type." },
  { "en": "Apa Itu Edge Computing?", "id": "Proses Data Di Lokasi Alat." },
  { "en": "Apa Itu Fog Computing?", "id": "Proses Data Di Antara Cloud." },
  { "en": "Apa Itu Digital Twin?", "id": "Replika Digital Aset Fisik." },
  { "en": "Apa Itu SAIDI Index?", "id": "Durasi Padam Rata Rata Tahunan." },
  { "en": "Kepanjangan SAIDI Adalah?", "id": "System Average Interruption Duration Index." },
  { "en": "Apa Itu SAIFI Index?", "id": "Frekuensi Padam Rata Rata Tahunan." },
  { "en": "Kepanjangan SAIFI Adalah?", "id": "System Average Interruption Frequency Index." },
  { "en": "Apa Itu CAIDI Index?", "id": "Durasi Rata Rata Per Gangguan." },
  { "en": "Apa Itu MAIFI Index?", "id": "Frekuensi Padam Sesaat Rata Rata." },
  { "en": "Apa Itu ENS (Energy Not Supplied)?", "id": "Total Energi Hilang Saat Padam." },
  { "en": "Apa Itu LOLP (Loss Of Load Probability)?", "id": "Peluang Beban Tidak Terlayani." },
  { "en": "Apa Itu Sistem Pembumian TT?", "id": "Grounding Netral Dan Alat Terpisah." },
  { "en": "Apa Itu Sistem Pembumian TN-C?", "id": "Netral Dan Grounding Gabung Penuh." },
  { "en": "Apa Itu Sistem Pembumian TN-S?", "id": "Netral Dan Grounding Pisah Penuh." },
  { "en": "Apa Itu Sistem Pembumian TN-C-S?", "id": "Gabung Di Awal Pisah Kemudian." },
  { "en": "Apa Itu Sistem Pembumian IT?", "id": "Netral Tidak Terhubung Tanah." },
  { "en": "Sistem IT Wajib Menggunakan Alat?", "id": "Insulation Monitoring Device IMD." },
  { "en": "Di Mana Sistem IT Digunakan?", "id": "Ruang Operasi Rumah Sakit." },
  { "en": "Apa Itu NEC (National Electrical Code)?", "id": "Standar Instalasi Listrik Amerika." },
  { "en": "Apa Itu IEC (International Electrotechnical Commission)?", "id": "Standar Listrik Internasional Eropa." },
  { "en": "Kode Kabel Fasa IEC Adalah?", "id": "Coklat Hitam Abu." },
  { "en": "Kode Kabel Netral IEC Adalah?", "id": "Biru." },
  { "en": "Kode Kabel Ground IEC Adalah?", "id": "Kuning Hijau." },
  { "en": "Apa Itu Hazardous Area Class I?", "id": "Area Gas Atau Uap Mudah Terbakar." },
  { "en": "Apa Itu Hazardous Area Class II?", "id": "Area Debu Mudah Terbakar." },
  { "en": "Apa Itu Hazardous Area Class III?", "id": "Area Serat Terbang Mudah Terbakar." },
  { "en": "Apa Itu Division 1 NEC?", "id": "Bahaya Selalu Ada Normal." },
  { "en": "Apa Itu Division 2 NEC?", "id": "Bahaya Ada Saat Bocor." },
  { "en": "Apa Itu Full Bridge Converter?", "id": "Konverter DC AC Empat Sakelar." },
  { "en": "Apa Itu Half Bridge Converter?", "id": "Konverter DC AC Dua Sakelar." },
  { "en": "Apa Itu Push Pull Converter?", "id": "Menggunakan Trafo Center Tap." },
  { "en": "Apa Itu Forward Converter?", "id": "Mirip Flyback Tapi Ada Induktor." },
  { "en": "Apa Itu LLC Resonant Converter?", "id": "Dua Induktor Satu Kapasitor Resonansi." },
  { "en": "Keunggulan LLC Converter Adalah?", "id": "Efisiensi Tinggi Beban Bervariasi." },
  { "en": "Apa Itu ZVS (Zero Voltage Switching)?", "id": "Switching Saat Tegangan Nol." },
  { "en": "Apa Itu ZCS (Zero Current Switching)?", "id": "Switching Saat Arus Nol." },
  { "en": "Apa Itu Synchronous Rectification?", "id": "Ganti Dioda Output Dengan MOSFET." },
  { "en": "Tujuan Synchronous Rectification Adalah?", "id": "Mengurangi Rugi Tegangan Dioda." },
  { "en": "Apa Itu Interleaved Converter?", "id": "Dua Konverter Paralel Beda Fasa." },
  { "en": "Manfaat Interleaved Converter Adalah?", "id": "Mengurangi Ripple Arus Input Output." },
  { "en": "Apa Itu Voltage Multiplier Cockcroft?", "id": "Rangkaian Dioda Kapasitor Bertingkat." },
  { "en": "Apa Itu Marx Generator?", "id": "Pembangkit Pulsa Tegangan Tinggi." },
  { "en": "Apa Itu Tesla Coil Driver?", "id": "Pemicu Resonansi Koil Tesla." },
  { "en": "Apa Itu SSTC (Solid State Tesla Coil)?", "id": "Tesla Coil Menggunakan Transistor." },
  { "en": "Apa Itu DRSSTC?", "id": "Dual Resonant Solid State Tesla Coil." },
  { "en": "Apa Itu Induction Heating Coil?", "id": "Pemanas Logam Arus Eddy." },
  { "en": "Apa Itu Work Coil Induksi?", "id": "Kumparan Tembaga Pemanas Benda." },
  { "en": "Apa Itu Skin Depth Pemanas Induksi?", "id": "Kedalaman Panas Pada Logam." },
  { "en": "Frekuensi Rendah Induksi Untuk?", "id": "Pemanasan Logam Tebal Dalam." },
  { "en": "Frekuensi Tinggi Induksi Untuk?", "id": "Pemanasan Permukaan Tipis Hardening." },
  { "en": "Apa Itu IEC 62443?", "id": "Standar Keamanan Siber Industri." },
  { "en": "Apa Itu Zona Dan Conduit?", "id": "Metode Segmentasi Jaringan Aman." },
  { "en": "Apa Itu Security Level (SL)?", "id": "Tingkat Ketahanan Serangan Siber." },
  { "en": "SL 1 Berarti Melindungi Dari?", "id": "Kesalahan Tidak Sengaja Karyawan." },
  { "en": "SL 4 Berarti Melindungi Dari?", "id": "Serangan Negara Tingkat Tinggi." },
  { "en": "Apa Itu Industrial DMZ?", "id": "Zona Netral Antara IT OT." },
  { "en": "Apa Itu Data Diode?", "id": "Alat Komunikasi Satu Arah Fisik." },
  { "en": "Apa Itu Motor Linear Induksi?", "id": "Motor Induksi Dibentangkan Lurus." },
  { "en": "Apa Itu Motor Linear Sinkron?", "id": "Motor Magnet Permanen Lurus." },
  { "en": "Aplikasi Motor Linear Adalah?", "id": "Kereta Maglev Dan Mesin CNC." },
  { "en": "Apa Itu Voice Coil Motor?", "id": "Penggerak Lensa Kamera Fokus." },
  { "en": "Apa Itu Piezo Motor?", "id": "Motor Gerak Mikron Presisi." },
  { "en": "Apa Itu Ultrasonic Motor?", "id": "Motor Lensa Kamera Canon." },
  { "en": "Apa Itu Hysteresis Motor?", "id": "Motor Sinkron Rotor Baja Keras." },
  { "en": "Keunggulan Hysteresis Motor Adalah?", "id": "Sangat Halus Minim Getaran." },
  { "en": "Apa Itu Reluctance Motor?", "id": "Motor Torsi Reluktansi Magnet." },
  { "en": "Apa Itu Switched Reluctance Motor?", "id": "Motor Tanpa Magnet Rotor Gerigi." },
  { "en": "Apa Itu Motor Stepper Hybrid?", "id": "Gabungan Magnet Dan Reluktansi." },
  { "en": "Sudut Langkah Stepper Hybrid Standar?", "id": "1,8 Derajat Per Langkah." },
  { "en": "Apa Itu Motor Stepper Bipolar?", "id": "4 Kabel Dua Kumparan Terpisah." },
  { "en": "Apa Itu Motor Stepper Unipolar?", "id": "5 Atau 6 Kabel Center Tap." },
  { "en": "Driver Stepper A4988 Adalah?", "id": "Driver Bipolar Populer Printer 3D." },
  { "en": "Apa Itu Current Chopping Driver?", "id": "Membatasi Arus PWM Konstan." },
  { "en": "Apa Itu Microstepping 1/16?", "id": "16 Langkah Mikro Per Langkah." },
  { "en": "Apa Itu Stall Detection Stepper?", "id": "Deteksi Motor Macet Tanpa Sensor." },
  { "en": "Apa Itu Closed Loop Stepper?", "id": "Stepper Dengan Encoder Posisi." },
  { "en": "Apa Itu Metrologi Listrik?", "id": "Ilmu Pengukuran Besaran Listrik." },
  { "en": "Apa Itu Standar Primer?", "id": "Standar Acuan Tertinggi Negara." },
  { "en": "Apa Itu Standar Sekunder?", "id": "Standar Acuan Laboratorium Kalibrasi." },
  { "en": "Apa Itu Standar Kerja?", "id": "Alat Ukur Operasional Harian." },
  { "en": "Apa Itu Ketidakpastian Pengukuran?", "id": "Rentang Keraguan Hasil Ukur." },
  { "en": "Apa Itu Josephson Junction?", "id": "Standar Tegangan Volt Primer." },
  { "en": "Apa Itu Quantum Hall Effect?", "id": "Standar Hambatan Ohm Primer." },
  { "en": "Apa Itu Jam Atom Cesium?", "id": "Standar Waktu Dan Frekuensi." },
  { "en": "Apa Itu Kelvin Varley Divider?", "id": "Pembagi Tegangan Presisi Tinggi." },
  { "en": "Apa Itu Standard Cell Weston?", "id": "Baterai Referensi Tegangan Kuno." },
  { "en": "Apa Itu 6.5 Digit Multimeter?", "id": "Multimeter Presisi Laboratorium." },
  { "en": "Apa Itu 4 Wire Measurement?", "id": "Ukur Hambatan Abaikan Kabel." },
  { "en": "Apa Itu Guard Terminal?", "id": "Terminal Pelindung Arus Bocor." },
  { "en": "Apa Itu QPSK Modulation?", "id": "Quadrature Phase Shift Keying." },
  { "en": "Apa Itu 16-QAM Modulation?", "id": "16 Quadrature Amplitude Modulation." },
  { "en": "Apa Itu Constellation Diagram?", "id": "Grafik Titik Simbol Modulasi." },
  { "en": "Apa Itu Symbol Rate?", "id": "Jumlah Simbol Per Detik." },
  { "en": "Apa Itu Bit Error Rate (BER)?", "id": "Rasio Kesalahan Bit Data." },
  { "en": "Apa Itu Signal To Noise Ratio (SNR)?", "id": "Perbandingan Sinyal Dan Noise." },
  { "en": "Apa Itu Eb/N0 Ratio?", "id": "Energi Bit Per Noise Density." },
  { "en": "Apa Itu Shannon Limit?", "id": "Batas Maksimum Kapasitas Saluran." },
  { "en": "Apa Itu Channel Bandwidth?", "id": "Lebar Frekuensi Saluran Data." },
  { "en": "Apa Itu Spectral Efficiency?", "id": "Bit Per Detik Per Hertz." },
  { "en": "Apa Itu OFDM (Orthogonal Frequency Division)?", "id": "Modulasi Banyak Subcarrier Rapat." },
  { "en": "Apa Itu Cyclic Prefix OFDM?", "id": "Interval Penjaga Antar Simbol." },
  { "en": "Apa Itu Fast Fourier Transform (FFT)?", "id": "Algoritma Ubah Waktu Ke Frekuensi." },
  { "en": "Apa Itu Inverse FFT (IFFT)?", "id": "Algoritma Ubah Frekuensi Ke Waktu." },
  { "en": "Apa Itu Subcarrier Spacing?", "id": "Jarak Frekuensi Antar Subcarrier." },
  { "en": "Apa Itu Pilot Carrier?", "id": "Sinyal Referensi Fasa Amplitudo." },
  { "en": "Apa Itu Guard Band?", "id": "Celah Kosong Antar Saluran." },
  { "en": "Apa Itu Frequency Hopping?", "id": "Pindah Frekuensi Secara Acak." },
  { "en": "Apa Itu Spread Spectrum?", "id": "Menyebar Sinyal Ke Lebar Pita." },
  { "en": "Apa Itu DSSS (Direct Sequence Spread Spectrum)?", "id": "Modulasi Kode Pseudo Noise." },
  { "en": "Apa Itu CDMA (Code Division Multiple Access)?", "id": "Akses Jamak Kode Unik." },
  { "en": "Apa Itu TDMA (Time Division Multiple Access)?", "id": "Akses Jamak Pembagian Waktu." },
  { "en": "Apa Itu FDMA (Frequency Division Multiple Access)?", "id": "Akses Jamak Pembagian Frekuensi." },
  { "en": "Apa Itu Duplexing FDD?", "id": "Kirim Terima Beda Frekuensi." },
  { "en": "Apa Itu Duplexing TDD?", "id": "Kirim Terima Beda Waktu." },
  { "en": "Apa Itu PCB Measling?", "id": "Bercak Putih Di Dalam Papan." },
  { "en": "Apa Itu PCB Crazing?", "id": "Retak Halus Di Dalam Papan." },
  { "en": "Apa Itu PCB Delamination?", "id": "Lapisan Papan Terkelupas Pisah." },
  { "en": "Apa Itu PCB Bow And Twist?", "id": "Papan Melengkung Dan Melintir." },
  { "en": "Apa Itu Solder Mask Bridge?", "id": "Jembatan Cat Antar Pad." },
  { "en": "Apa Itu Solder Mask Slivers?", "id": "Serpihan Cat Yang Mengelupas." },
  { "en": "Apa Itu Etch Factor PCB?", "id": "Rasio Etsa Samping Dan Bawah." },
  { "en": "Apa Itu Undercut PCB?", "id": "Etsa Berlebih Di Bawah Jalur." },
  { "en": "Apa Itu Overhang PCB?", "id": "Sisa Plating Di Atas Undercut." },
  { "en": "Apa Itu Aspect Ratio Via?", "id": "Rasio Tebal Papan Dan Diameter." },
  { "en": "Apa Itu Pad Lift PCB?", "id": "Pad Tembaga Terangkat Lepas." },
  { "en": "Apa Itu Blow Hole Solder?", "id": "Lubang Gas Pada Timah Solder." },
  { "en": "Apa Itu Pin Hole Solder?", "id": "Lubang Jarum Kecil Di Timah." },
  { "en": "Apa Itu Dewetting Solder?", "id": "Timah Menarik Diri Dari Pad." },
  { "en": "Apa Itu Non Wetting Solder?", "id": "Timah Tidak Menempel Sama Sekali." },
  { "en": "Apa Itu Head In Pillow Defect?", "id": "Bola BGA Tidak Menyatu Pasta." },
  { "en": "Apa Itu Grape Effect Solder?", "id": "Permukaan Timah Kasar Seperti Anggur." },
  { "en": "Apa Itu Whisker Growth?", "id": "Kristal Timah Tumbuh Seperti Jarum." },
  { "en": "Apa Itu Electromigration PCB?", "id": "Perpindahan Ion Tembaga Antar Jalur." },
  { "en": "Apa Itu CAF (Conductive Anodic Filament)?", "id": "Hubung Singkat Serat Kaca PCB." },
  { "en": "Apa Itu Radar FMCW?", "id": "Frequency Modulated Continuous Wave." },
  { "en": "Apa Itu Doppler Effect Radar?", "id": "Perubahan Frekuensi Akibat Gerakan." },
  { "en": "Apa Itu Radar Cross Section (RCS)?", "id": "Ukuran Pantulan Radar Objek." },
  { "en": "Apa Itu LiDAR Sensor?", "id": "Light Detection And Ranging." },
  { "en": "Apa Itu Time Of Flight (ToF)?", "id": "Waktu Tempuh Cahaya Pulang Pergi." },
  { "en": "Apa Itu Point Cloud LiDAR?", "id": "Kumpulan Titik Data 3 Dimensi." },
  { "en": "Apa Itu Solid State LiDAR?", "id": "LiDAR Tanpa Bagian Bergerak." },
  { "en": "Apa Itu Ultrasonic Sensor Blind Zone?", "id": "Jarak Terdekat Tak Terbaca Sensor." },
  { "en": "Apa Itu Beam Angle Ultrasonic?", "id": "Sudut Pancaran Gelombang Suara." },
  { "en": "Apa Itu PIR Sensor Fresnel Lens?", "id": "Lensa Fokus Cahaya Inframerah." },
  { "en": "Apa Itu Sensitivity Adjustment PIR?", "id": "Pengatur Jarak Deteksi Gerak." },
  { "en": "Apa Itu Time Delay Adjustment PIR?", "id": "Pengatur Lama Nyala Output." },
  { "en": "Apa Itu Lux Adjustment PIR?", "id": "Pengatur Ambang Cahaya Siang." },
  { "en": "Apa Itu Strain Gauge Gauge Factor?", "id": "Sensitivitas Perubahan Resistansi Regangan." },
  { "en": "Apa Itu Load Cell Hysteresis?", "id": "Beda Nilai Beban Naik Turun." },
  { "en": "Apa Itu Load Cell Creep?", "id": "Perubahan Nilai Beban Tetap Lama." },
  { "en": "Apa Itu Load Cell Zero Balance?", "id": "Output Saat Tanpa Beban." },
  { "en": "Apa Itu RTD Alpha Coefficient?", "id": "Perubahan Resistansi Per Suhu." },
  { "en": "Apa Itu RTD Self Heating?", "id": "Panas Akibat Arus Pengukuran." },
  { "en": "Apa Itu Thermistor Beta Value?", "id": "Karakteristik Kurva Suhu NTC." },
  { "en": "Apa Itu Thermocouple Seebeck Coefficient?", "id": "Tegangan Per Perubahan Suhu." },
  { "en": "Apa Itu Extension Wire Thermocouple?", "id": "Kabel Perpanjangan Material Sama." },
  { "en": "Apa Itu Compensating Wire Thermocouple?", "id": "Kabel Perpanjangan Material Beda Murah." },
  { "en": "Apa Itu Grounded Junction Thermocouple?", "id": "Ujung Sensor Menyatu Dengan Selongsong." },
  { "en": "Apa Itu Ungrounded Junction Thermocouple?", "id": "Ujung Sensor Terisolasi Dari Selongsong." },
  { "en": "Apa Itu Exposed Junction Thermocouple?", "id": "Ujung Sensor Terbuka Tanpa Selongsong." },
  { "en": "Apa Itu Response Time Sensor?", "id": "Waktu Mencapai 63 Persen Nilai." },
  { "en": "Apa Itu IP69K Rating?", "id": "Tahan Semprotan Air Panas Tekanan." },
  { "en": "Apa Itu NEMA 4X Enclosure?", "id": "Tahan Air Dan Korosi Luar." },
  { "en": "Apa Itu NEMA 12 Enclosure?", "id": "Tahan Debu Dan Tetesan Oli." },
  { "en": "Apa Itu Explosion Proof Ex d?", "id": "Tahan Ledakan Internal Tanpa Keluar." },
  { "en": "Apa Itu Increased Safety Ex e?", "id": "Mencegah Percikan Api Dan Panas." },
  { "en": "Apa Itu Intrinsic Safety Ex i?", "id": "Membatasi Energi Bawah Titik Nyala." },
  { "en": "Apa Itu Purged Pressurized Ex p?", "id": "Memberi Tekanan Udara Bersih Dalam." },
  { "en": "Apa Itu Oil Immersion Ex o?", "id": "Rendam Minyak Mencegah Kontak Gas." },
  { "en": "Apa Itu Encapsulation Ex m?", "id": "Cor Resin Menutup Sumber Api." },
  { "en": "Apa Itu Non Sparking Ex n?", "id": "Peralatan Normal Tidak Memercik." },
  { "en": "Apa Itu Dust Ignition Proof?", "id": "Tahan Debu Mudah Terbakar." },
  { "en": "Apa Itu Temperature Class T1?", "id": "Permukaan Maksimal 450 Derajat Celcius." },
  { "en": "Apa Itu Temperature Class T6?", "id": "Permukaan Maksimal 85 Derajat Celcius." },
  { "en": "Apa Itu Gas Group IIC?", "id": "Gas Hidrogen Dan Asetilen Bahaya." },
  { "en": "Apa Itu Gas Group IIB?", "id": "Gas Etilen Bahaya Menengah." },
  { "en": "Apa Itu Gas Group IIA?", "id": "Gas Propana Bahaya Rendah." },
  { "en": "Apa Itu ATEX Directive?", "id": "Standar Area Berbahaya Uni Eropa." },
  { "en": "Apa Itu IECEx Scheme?", "id": "Sertifikasi Internasional Area Berbahaya." },
  { "en": "Apa Itu Safety Integrity Level 1?", "id": "Pengurangan Risiko Rendah." },
  { "en": "Apa Itu Safety Integrity Level 3?", "id": "Pengurangan Risiko Tinggi." },
  { "en": "Apa Itu PFD (Probability Failure Demand)?", "id": "Peluang Gagal Saat Dibutuhkan." },
  { "en": "Apa Itu RRF (Risk Reduction Factor)?", "id": "Faktor Pengurangan Risiko Sistem." },
  { "en": "Apa Itu SIF (Safety Instrumented Function)?", "id": "Fungsi Keselamatan Otomatis Spesifik." },
  { "en": "Apa Itu Logic Solver SIS?", "id": "PLC Khusus Safety System." },
  { "en": "Apa Itu Final Element SIS?", "id": "Valve Atau Breaker Eksekusi Safety." },
  { "en": "Apa Itu Partial Stroke Test?", "id": "Uji Gerak Valve Sebagian." },
  { "en": "Apa Itu Proof Test Interval?", "id": "Jadwal Uji Fungsi Penuh." },
  { "en": "Apa Itu Mismatching Loss RF?", "id": "Rugi Daya Akibat Impedansi Beda." },
  { "en": "Apa Itu Friis Transmission Equation?", "id": "Hitung Daya Terima Sinyal Radio." },
  { "en": "Apa Itu Free Space Path Loss?", "id": "Rugi Sinyal Di Ruang Hampa." },
  { "en": "Apa Itu Multipath Fading?", "id": "Sinyal Rusak Akibat Pantulan Ganda." },
  { "en": "Apa Itu Rayleigh Fading?", "id": "Fluktuasi Sinyal Tanpa Jalur Lurus." },
  { "en": "Apa Itu Rician Fading?", "id": "Fluktuasi Sinyal Ada Jalur Lurus." },
  { "en": "Apa Itu Diversity Gain?", "id": "Perbaikan Sinyal Dengan Banyak Antena." },
  { "en": "Apa Itu Polarization Loss Factor?", "id": "Rugi Akibat Beda Polarisasi Antena." },
  { "en": "Apa Itu Hard Magnetic Material?", "id": "Susah Hilang Sifat Magnetnya." },
  { "en": "Apa Itu Soft Magnetic Material?", "id": "Mudah Jadi Magnet Dan Hilang." },
  { "en": "Magnet Permanen Dibuat Dari Bahan?", "id": "Hard Magnetic Material." },
  { "en": "Inti Trafo Dibuat Dari Bahan?", "id": "Soft Magnetic Material." },
  { "en": "Apa Itu Magnetic Domain?", "id": "Area Momen Magnetik Searah." },
  { "en": "Apa Itu Suhu Curie?", "id": "Suhu Hilang Sifat Magnet." },
  { "en": "Apa Itu Barkhausen Effect?", "id": "Noise Lompatan Domain Magnet." },
  { "en": "Apa Itu Magnetostriction?", "id": "Perubahan Bentuk Akibat Medan Magnet." },
  { "en": "Apa Itu Lorentz Force?", "id": "Gaya Pada Muatan Bergerak." },
  { "en": "Apa Itu Eddy Current Loss?", "id": "Panas Akibat Arus Putar Inti." },
  { "en": "Apa Itu Hysteresis Loss?", "id": "Panas Akibat Gesekan Molekul Magnet." },
  { "en": "Apa Itu Steinmetz Equation?", "id": "Rumus Hitung Rugi Inti Magnet." },
  { "en": "Apa Itu Lamination Factor?", "id": "Rasio Luas Besi Terhadap Total." },
  { "en": "Apa Itu Leakage Flux?", "id": "Fluks Magnet Yang Bocor Keluar." },
  { "en": "Apa Itu Fringing Flux?", "id": "Fluks Menggembung Di Celah Udara." },
  { "en": "Apa Itu Fill Factor Solar Cell?", "id": "Kualitas Kotak Kurva IV." },
  { "en": "Nilai Fill Factor Ideal Adalah?", "id": "Mendekati Angka 1." },
  { "en": "Apa Itu Isc (Short Circuit Current)?", "id": "Arus Maksimal Panel Surya." },
  { "en": "Apa Itu Voc (Open Circuit Voltage)?", "id": "Tegangan Maksimal Panel Surya." },
  { "en": "Apa Itu Pmax Panel Surya?", "id": "Daya Puncak Pada Titik MPP." },
  { "en": "Apa Itu Solar Insolation?", "id": "Energi Matahari Dalam Satu Hari." },
  { "en": "Apa Itu LID (Light Induced Degradation)?", "id": "Penurunan Daya Awal Panel Surya." },
  { "en": "Apa Itu Clock Skew?", "id": "Beda Waktu Tiba Sinyal Clock." },
  { "en": "Apa Itu Ground Bounce?", "id": "Lonjakan Tegangan Ground Sesaat." },
  { "en": "Apa Itu Vcc Sag?", "id": "Tegangan Suplai Turun Sesaat." },
  { "en": "Apa Itu Bulk Capacitor?", "id": "Kapasitor Besar Cadangan Energi." },
  { "en": "Apa Itu ESL (Equivalent Series Inductance)?", "id": "Induktansi Parasit Kaki Komponen." },
  { "en": "Apa Itu Self Resonant Frequency (SRF)?", "id": "Batas Frekuensi Kerja Kapasitor Induktor." },
  { "en": "Di Atas SRF Kapasitor Bersifat?", "id": "Induktif." },
  { "en": "Apa Itu Dielectric Absorption?", "id": "Baterai Memori Pada Kapasitor." },
  { "en": "Apa Itu Microphonics Capacitor?", "id": "Getaran Menjadi Noise Listrik." },
  { "en": "Apa Itu Temperature Coefficient Capacitor?", "id": "Perubahan Nilai Akibat Suhu." },
  { "en": "Kapasitor NP0 / C0G Bersifat?", "id": "Sangat Stabil Terhadap Suhu." },
  { "en": "Kapasitor X7R Bersifat?", "id": "Stabil Menengah Kapasitas Sedang." },
  { "en": "Kapasitor Y5V Bersifat?", "id": "Tidak Stabil Kapasitas Besar." },
  { "en": "Kapasitor Film Digunakan Untuk?", "id": "Audio High End Dan Tegangan." },
  { "en": "Kapasitor Mika Digunakan Untuk?", "id": "Frekuensi Tinggi RF Presisi." },
  { "en": "Kapasitor Polimer Digunakan Untuk?", "id": "Motherboard Komputer Low ESR." },
  { "en": "Apa Itu Trimmer Capacitor?", "id": "Kapasitor Variabel Obeng Kecil." },
  { "en": "Apa Itu Saturation Current Induktor?", "id": "Arus Saat Induktansi Turun." },
  { "en": "Apa Itu DCR (DC Resistance) Induktor?", "id": "Hambatan Kawat Tembaga Induktor." },
  { "en": "Apa Itu Mutual Inductance?", "id": "Induksi Antar Dua Kumparan." },
  { "en": "Apa Itu Coupling Coefficient (k)?", "id": "Efisiensi Transfer Fluks Magnet." },
  { "en": "Nilai k=1 Artinya?", "id": "Kopling Magnetik Sempurna." },
  { "en": "Apa Itu Leakage Inductance?", "id": "Induktansi Yang Tidak Terkopling." },
  { "en": "Apa Itu Turns Ratio Trafo?", "id": "Perbandingan Lilitan Primer Sekunder." },
  { "en": "Apa Itu Impedance Transformation Ratio?", "id": "Kuadrat Dari Rasio Lilitan." },
  { "en": "Apa Itu Dot Convention?", "id": "Tanda Polaritas Fasa Trafo." },
  { "en": "Apa Itu Bifilar Winding?", "id": "Dua Kawat Digulung Bersamaan." },
  { "en": "Tujuan Bifilar Winding Adalah?", "id": "Mengurangi Leakage Inductance." },
  { "en": "Apa Itu Planar Transformer?", "id": "Trafo Lilitan PCB Pipih." },
  { "en": "Apa Itu Gap Inti Flyback?", "id": "Celah Udara Simpan Energi." },
  { "en": "Trafo Flyback Berfungsi Sebagai?", "id": "Induktor Penyimpan Energi Ganda." },
  { "en": "Apa Itu Fluxgate Sensor?", "id": "Sensor Magnet Presisi Tinggi." },
  { "en": "Apa Itu Magnetometer?", "id": "Alat Ukur Kuat Medan Magnet." },
  { "en": "Apa Itu Gaussmeter?", "id": "Alat Ukur Fluks Magnet." },
  { "en": "Apa Itu SQUID Sensor?", "id": "Sensor Magnet Kuantum Superkonduktor." },
  { "en": "SQUID Digunakan Untuk?", "id": "Deteksi Sinyal Otak MEG." },
  { "en": "Apa Itu Resolver Motor?", "id": "Sensor Posisi Putaran Analog." },
  { "en": "Apa Itu LVDT Stroke?", "id": "Panjang Jarak Ukur Sensor." },
  { "en": "Apa Itu Null Voltage LVDT?", "id": "Tegangan Sisa Posisi Tengah." },
  { "en": "Apa Itu Synchro Motor?", "id": "Transmisi Sudut Putar Listrik." },
  { "en": "Apa Itu Ferrofluid?", "id": "Cairan Magnetik Pendingin Speaker." },
  { "en": "Apa Itu Magnet Neodymium?", "id": "Magnet Permanen Terkuat Bumi." },
  { "en": "Apa Itu Magnet Alnico?", "id": "Aluminium Nickel Cobalt." },
  { "en": "Kelebihan Magnet Alnico Adalah?", "id": "Tahan Suhu Sangat Tinggi." },
  { "en": "Apa Itu Magnet Samarium Cobalt?", "id": "Magnet Kuat Tahan Korosi." },
  { "en": "Apa Itu Magnetic Shielding?", "id": "Membelokkan Garis Gaya Magnet." },
  { "en": "Bahan Shielding Magnet Terbaik?", "id": "Mu-Metal Permeabilitas Tinggi." },
  { "en": "Apa Itu Permeabilitas Relatif?", "id": "Kemampuan Bahan Mengalirkan Fluks." },
  { "en": "Permeabilitas Udara Adalah?", "id": "Satu." },
  { "en": "Permeabilitas Besi Lunak Adalah?", "id": "Ribuan Kali Udara." },
  { "en": "Apa Itu Air Core Coil?", "id": "Induktor Tanpa Inti Besi." },
  { "en": "Kelebihan Air Core Adalah?", "id": "Tidak Ada Saturasi Magnet." },
  { "en": "Apa Itu Skin Effect Loss?", "id": "Rugi Tahanan Frekuensi Tinggi." },
  { "en": "Apa Itu Proximity Effect Loss?", "id": "Rugi Akibat Kawat Berdekatan." },
  { "en": "Kabel Litz Wire Mengurangi?", "id": "Skin Dan Proximity Effect." },
  { "en": "Apa Itu Quality Factor (Q)?", "id": "Rasio Reaktansi Dan Resistansi." },
  { "en": "Induktor Q Tinggi Artinya?", "id": "Rugi Energi Rendah Efisien." },
  { "en": "Apa Itu Self Capacitance Induktor?", "id": "Kapasitansi Antar Lilitan Kawat." },
  { "en": "Apa Itu Color Code Induktor?", "id": "Gelang Warna Nilai Induktansi." },
  { "en": "Induktor Coklat Hitam Merah?", "id": "1000 Micro Henry." },
  { "en": "Induktor Merah Merah Coklat?", "id": "220 Micro Henry." },
  { "en": "Apa Itu Bead Inductor?", "id": "Manik Ferit Satu Kawat." },
  { "en": "Apa Itu Wireless Charging Coil?", "id": "Kumparan Transfer Daya Induktif." },
  { "en": "Standar Wireless Charging Adalah?", "id": "Qi Standard." },
  { "en": "Frekuensi Qi Wireless Charging?", "id": "100 Sampai 200 kHz." },
  { "en": "Apa Itu NFC Coil?", "id": "Antena Komunikasi Jarak Dekat." },
  { "en": "Apa Itu Simbol Kontak NO?", "id": "Dua Garis Terpisah Tidak Nyambung." },
  { "en": "Apa Itu Simbol Kontak NC?", "id": "Dua Garis Terhubung Ada Coretan." },
  { "en": "Apa Itu Simbol Grounding Clean Earth?", "id": "Garis Tanah Dalam Lingkaran." },
  { "en": "Apa Itu Simbol Shielded Cable?", "id": "Garis Putus Putus Keliling Kabel." },
  { "en": "Apa Itu Simbol Chassis Ground?", "id": "Garis Menyerupai Garpu Tanah." },
  { "en": "Apa Itu Simbol Transformator Arus (CT)?", "id": "Lingkaran Di Atas Garis Lurus." },
  { "en": "Apa Itu Simbol Transformator Tegangan (PT)?", "id": "Dua Lingkaran Berpotongan." },
  { "en": "Apa Itu Simbol Circuit Breaker Drawout?", "id": "Simbol Breaker Dengan Panah Keluar." },
  { "en": "Apa Itu Simbol Limit Switch NO?", "id": "Kontak Dengan Segitiga Di Bawah." },
  { "en": "Apa Itu Simbol Limit Switch NC?", "id": "Kontak Dengan Segitiga Di Atas." },
  { "en": "Apa Itu Simbol Proximity Sensor?", "id": "Wajik Dengan Garis Dua Sisi." },
  { "en": "Apa Itu Simbol Emergency Stop?", "id": "Tombol Jamur Setengah Lingkaran." },
  { "en": "Apa Itu Simbol Solenoid Valve?", "id": "Kotak Dengan Garis Miring." },
  { "en": "Apa Itu Simbol Motor 3 Fasa?", "id": "Lingkaran Dengan Tulisan M3 Tilde." },
  { "en": "Apa Itu Simbol Lampu Indikator?", "id": "Lingkaran Dengan Tanda Silang." },
  { "en": "Apa Itu Simbol Dioda Zener?", "id": "Segitiga Garis Bengkok Huruf Z." },
  { "en": "Apa Itu Simbol Dioda Schottky?", "id": "Segitiga Garis Bengkok Huruf S." },
  { "en": "Apa Itu Simbol Transistor NPN?", "id": "Panah Emitter Keluar." },
  { "en": "Apa Itu Simbol Transistor PNP?", "id": "Panah Emitter Masuk." },
  { "en": "Apa Itu Simbol MOSFET N-Channel?", "id": "Panah Masuk Ke Gate." },
  { "en": "Apa Itu Simbol Op-Amp?", "id": "Segitiga Input Plus Minus." },
  { "en": "Apa Itu Simbol Variable Resistor?", "id": "Resistor Dengan Panah Tengah." },
  { "en": "Apa Itu Simbol Fuse?", "id": "Kotak Atau Gelombang Sinus." },
  { "en": "Apa Itu DLMS Protocol?", "id": "Device Language Message Specification." },
  { "en": "Apa Itu COSEM Object Model?", "id": "Companion Specification For Energy Metering." },
  { "en": "Apa Itu OBIS Code?", "id": "Object Identification System." },
  { "en": "Kode OBIS 1.8.0 Adalah?", "id": "Total Energi Aktif Import." },
  { "en": "Kode OBIS 2.8.0 Adalah?", "id": "Total Energi Aktif Export." },
  { "en": "Apa Itu HES (Head End System)?", "id": "Server Pusat Pengumpul Data Meter." },
  { "en": "Apa Itu MDM (Meter Data Management)?", "id": "Sistem Pengolah Data Tagihan." },
  { "en": "Apa Itu Concentrator Data?", "id": "Pengumpul Data Dari Banyak Meter." },
  { "en": "Apa Itu AMI (Advanced Metering Infrastructure)?", "id": "Infrastruktur Meter Cerdas Terintegrasi." },
  { "en": "Apa Itu AMR (Automatic Meter Reading)?", "id": "Pembacaan Meter Satu Arah Saja." },
  { "en": "Apa Itu Token TID?", "id": "Token Identifier Key Token Listrik." },
  { "en": "Apa Itu Key Change Token?", "id": "Token Ganti Kunci Enkripsi KWH." },
  { "en": "Apa Itu Clear Tamper Token?", "id": "Token Hapus Status Perusakan." },
  { "en": "Apa Itu CBEMA Curve?", "id": "Kurva Toleransi Peralatan Komputer." },
  { "en": "Apa Itu ITIC Curve?", "id": "Kurva Standar Baru Pengganti CBEMA." },
  { "en": "Apa Itu SEMI F47 Curve?", "id": "Kurva Toleransi Peralatan Semikonduktor." },
  { "en": "Tegangan Di Luar Kurva Menyebabkan?", "id": "Kerusakan Atau Malfungsi Alat." },
  { "en": "Apa Itu Ziegler Nichols Method?", "id": "Metode Tuning PID Klasik." },
  { "en": "Apa Itu Ultimate Gain Ku?", "id": "Gain Saat Sistem Mulai Osilasi." },
  { "en": "Apa Itu Ultimate Period Tu?", "id": "Periode Osilasi Saat Gain Kritis." },
  { "en": "Apa Itu Quarter Decay Ratio?", "id": "Amplitudo Gelombang Kedua Seperempat." },
  { "en": "Apa Itu Cohen Coon Method?", "id": "Metode Tuning Untuk Deadtime Besar." },
  { "en": "Apa Itu Lambda Tuning?", "id": "Tuning Untuk Kestabilan Tanpa Overshoot." },
  { "en": "Apa Itu Bump Test Tuning?", "id": "Uji Respon Step Open Loop." },
  { "en": "Apa Itu Process Reaction Curve?", "id": "Grafik Respon Output Terhadap Input." },
  { "en": "Apa Itu IEEE 112 Method B?", "id": "Standar Uji Efisiensi Motor." },
  { "en": "Apa Itu Segregated Loss Method?", "id": "Menghitung Rugi Rugi Secara Terpisah." },
  { "en": "Apa Itu Stray Load Loss?", "id": "Rugi Tambahan Akibat Beban." },
  { "en": "Nilai Stray Load Loss Asumsi?", "id": "Biasanya 1 Sampai 2 Persen." },
  { "en": "Apa Itu Eh-Star Method?", "id": "Metode Uji Stray Load Loss." },
  { "en": "Apa Itu High Impedance Fault?", "id": "Gangguan Tanah Arus Sangat Kecil." },
  { "en": "Contoh High Impedance Fault?", "id": "Kabel Putus Jatuh Di Aspal." },
  { "en": "Mengapa Sulit Deteksi HIF?", "id": "Arus Mirip Beban Normal." },
  { "en": "Apa Itu Incipient Fault?", "id": "Gangguan Awal Yang Berkembang Lambat." },
  { "en": "Apa Itu Sympathetic Tripping?", "id": "Breaker Sehat Ikut Trip." },
  { "en": "Apa Itu Load Encroachment?", "id": "Beban Tinggi Terbaca Sebagai Gangguan." },
  { "en": "Relay Distance Salah Baca Saat?", "id": "Terjadi Load Encroachment." },
  { "en": "Apa Itu Blinder Relay?", "id": "Membatasi Area Trip Impedansi." },
  { "en": "Apa Itu Cross Polarization Antena?", "id": "Pancaran Tegak Lurus Polarisasi Utama." },
  { "en": "Apa Itu Axial Ratio Antena?", "id": "Kualitas Polarisasi Melingkar Antena." },
  { "en": "Nilai Axial Ratio Sempurna?", "id": "0 dB Atau 1." },
  { "en": "Apa Itu Half Power Beamwidth?", "id": "Sudut Saat Daya Turun Setengah." },
  { "en": "Apa Itu Effective Aperture Antena?", "id": "Luas Penampang Tangkap Sinyal." },
  { "en": "Apa Itu Radome Antena?", "id": "Kubah Pelindung Cuaca Antena." },
  { "en": "Bahan Radome Harus Bersifat?", "id": "Transparan Terhadap Gelombang Radio." },
  { "en": "Apa Itu Voltage Depression NiCd?", "id": "Tegangan Turun Akibat Kristal Besar." },
  { "en": "Apa Itu Memory Effect Baterai?", "id": "Kapasitas Berkurang Jika Cas Tanggung." },
  { "en": "Baterai Jenis Apa Bebas Memory?", "id": "Lithium Ion Dan LiPo." },
  { "en": "Apa Itu Priming Charge?", "id": "Cas Awal Baterai Baru Disimpan." },
  { "en": "Apa Itu Dendrite Growth Lithium?", "id": "Jarum Lithium Tembus Separator." },
  { "en": "Apa Itu Solid Electrolyte Interface (SEI)?", "id": "Lapisan Pelindung Anoda Lithium." },
  { "en": "Lapisan SEI Terbentuk Saat?", "id": "Pengisian Pertama Kali Di Pabrik." },
  { "en": "Apa Itu Capacity Fading?", "id": "Penurunan Kapasitas Seiring Waktu." },
  { "en": "Apa Itu Calendar Life Baterai?", "id": "Umur Baterai Berdasarkan Waktu." },
  { "en": "Apa Itu Cycle Life Baterai?", "id": "Umur Baterai Berdasarkan Jumlah Cas." },
  { "en": "Apa Itu Harmonic Derating Factor?", "id": "Faktor Pengurangan Beban Trafo." },
  { "en": "Apa Itu Triplen Harmonic Neutral?", "id": "Arus Netral 3 Kali Fasa." },
  { "en": "Apa Itu Zero Sequence Filter?", "id": "Trafo Zigzag Pembuang Harmonisa." },
  { "en": "Apa Itu Active Harmonic Filter?", "id": "Inverter Penyuntik Arus Lawan." },
  { "en": "Apa Itu Passive Harmonic Filter?", "id": "Rangkaian LC Penala Frekuensi." },
  { "en": "Apa Itu Hybrid Harmonic Filter?", "id": "Gabungan Filter Aktif Dan Pasif." },
  { "en": "Apa Itu Displacement Power Factor?", "id": "Faktor Daya Gelombang Dasar Saja." },
  { "en": "Apa Itu True Power Factor?", "id": "Faktor Daya Termasuk Harmonisa." },
  { "en": "Apa Itu Distortion Power Factor?", "id": "Faktor Daya Akibat Distorsi." },
  { "en": "Rumus True Power Factor?", "id": "Displacement PF Kali Distortion PF." },
  { "en": "Apa Itu Ferrofluid Speaker?", "id": "Cairan Magnet Pendingin Voice Coil." },
  { "en": "Apa Itu Thiele Small Parameters?", "id": "Parameter Fisik Desain Box Speaker." },
  { "en": "Apa Itu Fs (Resonant Frequency)?", "id": "Frekuensi Resonansi Udara Bebas Speaker." },
  { "en": "Apa Itu Qts Speaker?", "id": "Total Q Faktor Driver." },
  { "en": "Apa Itu Vas Speaker?", "id": "Volume Ekivalen Kepatuhan Suspensi." },
  { "en": "Apa Itu Xmax Speaker?", "id": "Jarak Gerak Maksimum Linier Konus." },
  { "en": "Apa Itu Sensitivity 1W/1m?", "id": "Keras Suara 1 Watt 1 Meter." },
  { "en": "Apa Itu Box Sealed (Tertutup)?", "id": "Box Speaker Tanpa Lubang Angin." },
  { "en": "Apa Itu Box Ported (Bass Reflex)?", "id": "Box Speaker Dengan Lubang Angin." },
  { "en": "Kelebihan Box Ported Adalah?", "id": "Bass Lebih Kuat Efisien." },
  { "en": "Kelebihan Box Sealed Adalah?", "id": "Respon Bass Lebih Akurat." },
  { "en": "Apa Kepanjangan DCS (Distributed Control System)?", "id": "Sistem Kontrol Terdistribusi." },
  { "en": "Apa Perbedaan Utama DCS Dan SCADA?", "id": "DCS Berorientasi Proses SCADA Data." },
  { "en": "Apa Itu Remote Terminal Unit (RTU)?", "id": "Perangkat Pengumpul Data Lapangan." },
  { "en": "RTU Berkomunikasi Dengan Master Menggunakan?", "id": "Radio Atau Kabel Serial." },
  { "en": "Apa Itu Human Machine Interface (HMI)?", "id": "Layar Antarmuka Operator Mesin." },
  { "en": "Apa Itu Alarm Management System?", "id": "Sistem Pengelolaan Peringatan Bahaya." },
  { "en": "Apa Itu Nuisance Alarm?", "id": "Alarm Palsu Yang Mengganggu." },
  { "en": "Apa Itu Alarm Shelving?", "id": "Menyembunyikan Alarm Sementara." },
  { "en": "Apa Itu Sequence Of Events (SOE)?", "id": "Rekaman Urutan Kejadian Milidetik." },
  { "en": "Apa Itu Waktu Beban Puncak (WBP)?", "id": "Jam 17 Sampai 22 Malam." },
  { "en": "Apa Itu Luar Waktu Beban Puncak (LWBP)?", "id": "Jam 22 Sampai 17 Sore." },
  { "en": "Tarif Listrik Saat WBP Adalah?", "id": "Lebih Mahal Dari LWBP." },
  { "en": "Apa Itu kVARh Meter?", "id": "Pengukur Daya Reaktif Terpakai." },
  { "en": "Denda kVARh Dikenakan Jika?", "id": "Faktor Daya Di Bawah 0,85." },
  { "en": "Apa Itu Automatic Meter Reading (AMR)?", "id": "Pembacaan Meter Jarak Jauh." },
  { "en": "Modem AMR Biasanya Menggunakan Jaringan?", "id": "GSM GPRS Seluler." },
  { "en": "Apa Itu Token Listrik STS?", "id": "Standard Transfer Specification." },
  { "en": "Berapa Digit Kode Token Listrik?", "id": "20 Digit Angka." },
  { "en": "Apa Itu Soft Foot Motor?", "id": "Kaki Motor Tidak Menapak Rata." },
  { "en": "Dampak Soft Foot Adalah?", "id": "Vibrasi Tinggi Dan Poros Bengkok." },
  { "en": "Apa Itu Laser Alignment?", "id": "Meluruskan Poros Dengan Laser." },
  { "en": "Apa Itu Dial Indicator Alignment?", "id": "Meluruskan Poros Dengan Jarum Ukur." },
  { "en": "Apa Itu Bearing Fluting?", "id": "Kerusakan Alur Bearing Akibat Arus." },
  { "en": "Penyebab Bearing Fluting Adalah?", "id": "Arus Poros Dari VFD." },
  { "en": "Cara Mencegah Bearing Fluting?", "id": "Pasang Grounding Brush Poros." },
  { "en": "Apa Itu Thermography Motor?", "id": "Foto Panas Deteksi Masalah." },
  { "en": "Apa Itu Oil Analysis Trafo?", "id": "Uji Kimia Sampel Minyak." },
  { "en": "Apa Itu Furan Analysis?", "id": "Deteksi Degradasi Kertas Isolasi." },
  { "en": "Kandungan Furan Tinggi Menandakan?", "id": "Umur Kertas Isolasi Habis." },
  { "en": "Apa Itu SPI Mode 0?", "id": "Clock Idle Low Sample Rising." },
  { "en": "Apa Itu SPI Mode 1?", "id": "Clock Idle Low Sample Falling." },
  { "en": "Apa Itu SPI Mode 2?", "id": "Clock Idle High Sample Falling." },
  { "en": "Apa Itu SPI Mode 3?", "id": "Clock Idle High Sample Rising." },
  { "en": "Apa Itu I2C Clock Stretching?", "id": "Slave Menahan Clock Agar Tunggu." },
  { "en": "Apa Itu I2C Pull Up Resistor?", "id": "Menjaga Jalur Tetap High." },
  { "en": "Nilai Pull Up I2C Standar?", "id": "4,7 Kilo Ohm." },
  { "en": "Apa Itu UART Parity Odd?", "id": "Jumlah Bit 1 Harus Ganjil." },
  { "en": "Apa Itu UART Parity Even?", "id": "Jumlah Bit 1 Harus Genap." },
  { "en": "Apa Itu Stop Bit UART?", "id": "Tanda Akhir Paket Data." },
  { "en": "Apa Itu Flow Control RTS/CTS?", "id": "Kontrol Aliran Data Hardware." },
  { "en": "Apa Itu USB Differential Pair?", "id": "Dua Kabel Sinyal Berlawanan." },
  { "en": "Impedansi Kabel USB Adalah?", "id": "90 Ohm." },
  { "en": "Apa Itu Corona Inception Voltage?", "id": "Tegangan Mulai Muncul Korona." },
  { "en": "Apa Itu Corona Extinction Voltage?", "id": "Tegangan Korona Berhenti." },
  { "en": "Apa Itu Dry Band Arcing?", "id": "Loncat Api Isolator Basah Kering." },
  { "en": "Apa Itu Hydrophobicity Isolator?", "id": "Kemampuan Menolak Air." },
  { "en": "Isolator Polimer Memiliki Sifat?", "id": "Hydrophobic Atau Tolak Air." },
  { "en": "Apa Itu Leakage Distance?", "id": "Jarak Bocor Permukaan Isolator." },
  { "en": "Apa Itu Equivalent Salt Deposit Density (ESDD)?", "id": "Ukuran Polusi Garam Isolator." },
  { "en": "Apa Itu PCB Fiducial Mark?", "id": "Titik Referensi Mesin SMT." },
  { "en": "Apa Itu PCB Panelization?", "id": "Menggabungkan Banyak PCB Satu Papan." },
  { "en": "Apa Itu Breakaway Tab PCB?", "id": "Pinggiran PCB Yang Dipatahkan." },
  { "en": "Apa Itu V-Score PCB?", "id": "Garis Potong Patah Atas Bawah." },
  { "en": "Apa Itu Solder Mask Dam?", "id": "Penyekat Cat Antar Pad." },
  { "en": "Fungsi Solder Mask Dam?", "id": "Mencegah Solder Bridge." },
  { "en": "Apa Itu Thermal Relief Pad?", "id": "Pad Ground Dengan Jari Jari." },
  { "en": "Tujuan Thermal Relief Adalah?", "id": "Memudahkan Solder Manual." },
  { "en": "Apa Itu Blind Via?", "id": "Lubang Via Tidak Tembus." },
  { "en": "Apa Itu Buried Via?", "id": "Lubang Via Di Lapisan Dalam." },
  { "en": "Apa Itu Through Hole Via?", "id": "Lubang Via Tembus Atas Bawah." },
  { "en": "Apa Itu Castellated Hole?", "id": "Lubang Samping Setengah Lingkaran." },
  { "en": "Fungsi Castellated Hole Adalah?", "id": "Menyolder Modul Ke PCB Induk." },
  { "en": "Apa Itu Baterai NMC?", "id": "Nickel Manganese Cobalt." },
  { "en": "Tegangan Nominal Baterai NMC?", "id": "3,7 Volt." },
  { "en": "Apa Itu Baterai LTO (Lithium Titanate)?", "id": "Baterai Tahan Lama Cas Cepat." },
  { "en": "Tegangan Nominal Baterai LTO?", "id": "2,4 Volt." },
  { "en": "Apa Itu Dendrite Growth?", "id": "Kristal Lithium Menusuk Separator." },
  { "en": "Akibat Dendrite Growth Adalah?", "id": "Hubung Singkat Internal Baterai." },
  { "en": "Apa Itu Thermal Runaway?", "id": "Reaksi Panas Berantai Baterai." },
  { "en": "Apa Itu Battery Venting?", "id": "Pelepasan Gas Saat Overpressure." },
  { "en": "Apa Itu Depth Of Discharge (DoD)?", "id": "Persentase Pemakaian Kapasitas Baterai." },
  { "en": "DoD 80 Persen Artinya?", "id": "Sisa Baterai 20 Persen." },
  { "en": "Apa Itu Battery Cycle Life?", "id": "Jumlah Cas Hingga Rusak." },
  { "en": "Apa Itu Skin Effect?", "id": "Arus AC Di Permukaan Kabel." },
  { "en": "Skin Effect Meningkat Jika?", "id": "Frekuensi Semakin Tinggi." },
  { "en": "Apa Itu Proximity Effect?", "id": "Arus Terganggu Kabel Tetangga." },
  { "en": "Apa Itu Ferrite Bead?", "id": "Komponen Peredam Noise Frekuensi." },
  { "en": "Ferrite Bead Bersifat Resistif Pada?", "id": "Frekuensi Tinggi." },
  { "en": "Apa Itu Decoupling Capacitor?", "id": "Penyedia Arus Instan IC." },
  { "en": "Posisi Decoupling Capacitor Adalah?", "id": "Sangat Dekat Kaki Power IC." },
  { "en": "Nilai Decoupling Capacitor Standar?", "id": "100 Nano Farad." },
  { "en": "Apa Itu Bulk Capacitor?", "id": "Kapasitor Besar Di Input Power." },
  { "en": "Apa Itu Voltage Drop Kabel?", "id": "Penurunan Tegangan Akibat Hambatan." },
  { "en": "Batas Voltage Drop Standar?", "id": "Maksimal 3 Sampai 5 Persen." },
  { "en": "Apa Itu Power Factor Leading?", "id": "Arus Mendahului Tegangan Kapasitif." },
  { "en": "Apa Itu Power Factor Lagging?", "id": "Arus Tertinggal Tegangan Induktif." },
  { "en": "Apa Itu Voltage Swell?", "id": "Kenaikan Tegangan Sesaat." },
  { "en": "Apa Itu Voltage Sag?", "id": "Penurunan Tegangan Sesaat." },
  { "en": "Apa Itu Flicker Tegangan?", "id": "Kedipan Cepat Berulang Ulang." },
  { "en": "Satuan Flicker Adalah?", "id": "Pst Dan Plt." },
  { "en": "Apa Itu Total Harmonic Distortion (THD)?", "id": "Ukuran Cacat Gelombang Listrik." },
  { "en": "Standar THD Tegangan Maksimal?", "id": "5 Persen." },
  { "en": "Apa Itu K-Factor Trafo?", "id": "Rating Tahan Panas Harmonisa." },
  { "en": "Trafo K-13 Digunakan Untuk?", "id": "Beban Komputer Non Linear." },
  { "en": "Apa Itu Z Parameter Rangkaian?", "id": "Parameter Impedansi Open Circuit." },
  { "en": "Apa Itu Y Parameter Rangkaian?", "id": "Parameter Admitansi Short Circuit." },
  { "en": "Apa Itu H Parameter Rangkaian?", "id": "Parameter Hybrid Transistor BJT." },
  { "en": "Apa Itu ABCD Parameter Transmisi?", "id": "Parameter Transmisi Saluran Listrik." },
  { "en": "Apa Itu S Parameter Hamburan?", "id": "Scattering Parameter Gelombang Mikro." },
  { "en": "Apa Itu Reciprocal Network?", "id": "Respon Sama Walau Sumber Ditukar." },
  { "en": "Apa Itu Symmetrical Network?", "id": "Impedansi Input Output Sama." },
  { "en": "Apa Itu Maximum Power Transfer Theorem?", "id": "Impedansi Beban Sama Dengan Sumber." },
  { "en": "Apa Itu Millman's Theorem?", "id": "Tegangan Ekuivalen Sumber Paralel." },
  { "en": "Apa Itu Superposition Theorem?", "id": "Analisis Satu Sumber Bergantian." },
  { "en": "Apa Itu Thevenin Equivalent Circuit?", "id": "Satu Tegangan Satu Resistor Seri." },
  { "en": "Apa Itu Norton Equivalent Circuit?", "id": "Satu Arus Satu Resistor Paralel." },
  { "en": "Apa Itu HVDC LCC?", "id": "Line Commutated Converter Thyristor." },
  { "en": "Apa Itu HVDC VSC?", "id": "Voltage Source Converter IGBT." },
  { "en": "Apa Kelebihan HVDC VSC?", "id": "Bisa Start Tanpa Jaringan Aktif." },
  { "en": "Apa Itu Smoothing Reactor HVDC?", "id": "Induktor Besar Perata Arus DC." },
  { "en": "Apa Itu DC Filter HVDC?", "id": "Membuang Harmonisa Sisi DC." },
  { "en": "Apa Itu Valve Hall HVDC?", "id": "Ruangan Berisi Tumpukan Thyristor." },
  { "en": "Apa Itu Monopolar HVDC?", "id": "Satu Kabel Dengan Return Tanah." },
  { "en": "Apa Itu Bipolar HVDC?", "id": "Dua Kabel Positif Dan Negatif." },
  { "en": "Apa Itu Back To Back HVDC?", "id": "Hubungan Dua Grid Beda Frekuensi." },
  { "en": "Apa Itu Commutation Failure?", "id": "Gagal Padam Thyristor Saat Inverting." },
  { "en": "Apa Itu MTPA Control Motor?", "id": "Maximum Torque Per Ampere." },
  { "en": "Apa Itu Field Weakening Region?", "id": "Area Kecepatan Di Atas Nominal." },
  { "en": "Apa Itu Constant Torque Region?", "id": "Area Kecepatan Di Bawah Nominal." },
  { "en": "Apa Itu Back EMF Constant Ke?", "id": "Volt Per Radian Detik." },
  { "en": "Apa Itu Torque Constant Kt?", "id": "Newton Meter Per Ampere." },
  { "en": "Hubungan Nilai Ke Dan Kt?", "id": "Secara Teoritis Bernilai Sama." },
  { "en": "Apa Itu Cogging Torque?", "id": "Torsi Denyut Interaksi Magnet Gigi." },
  { "en": "Apa Itu Torque Ripple?", "id": "Fluktuasi Torsi Saat Berputar." },
  { "en": "Apa Itu Position Sensorless Control?", "id": "Kendali Motor Tanpa Encoder." },
  { "en": "Sensorless Control Menggunakan Apa?", "id": "Estimasi Back EMF Atau Fluks." },
  { "en": "Apa Itu Dead Time Compensation?", "id": "Koreksi Distorsi Tegangan Inverter." },
  { "en": "Apa Itu PCB Back Drilling?", "id": "Bor Membuang Sisa Tembaga Via." },
  { "en": "Tujuan Back Drilling Adalah?", "id": "Mengurangi Efek Stub Sinyal RF." },
  { "en": "Apa Itu Via Stub?", "id": "Sisa Via Tidak Terpakai." },
  { "en": "Via Stub Menyebabkan Apa?", "id": "Pantulan Sinyal Frekuensi Tinggi." },
  { "en": "Apa Itu Buried Capacitance PCB?", "id": "Kapasitor Di Dalam Lapisan PCB." },
  { "en": "Apa Itu Embedded Resistor PCB?", "id": "Resistor Film Tipis Dalam PCB." },
  { "en": "Apa Itu IPC Standard PCB?", "id": "Standar Internasional Manufaktur Elektronik." },
  { "en": "Apa Itu IPC Class 2?", "id": "Elektronik Umum Tahan Lama." },
  { "en": "Apa Itu IPC Class 3?", "id": "Elektronik Kritis Militer Medis." },
  { "en": "Apa Itu Solder Mask Swell?", "id": "Pemuian Masker Saat Fabrikasi." },
  { "en": "Apa Itu Annular Ring Breakout?", "id": "Lubang Bor Melenceng Keluar Pad." },
  { "en": "Apa Itu Bow And Twist?", "id": "Kelengkungan Papan PCB." },
  { "en": "Batas Bow Twist Standar Adalah?", "id": "Maksimal 0,75 Persen Panjang." },
  { "en": "Apa Itu Stress Cone Terminasi?", "id": "Pengendali Medan Listrik Ujung Kabel." },
  { "en": "Apa Itu Pothead Terminasi?", "id": "Terminasi Kabel HV Kuno Porselen." },
  { "en": "Apa Itu Semiconductive Tape Kabel?", "id": "Pita Perata Medan Listrik." },
  { "en": "Apa Itu Cable Lug Bimetal?", "id": "Sepatu Kabel Alumunium Tembaga." },
  { "en": "Mengapa Perlu Lug Bimetal?", "id": "Mencegah Korosi Galvanik Sambungan." },
  { "en": "Apa Itu Shear Bolt Connector?", "id": "Baut Putus Saat Torsi Pas." },
  { "en": "Apa Itu Heat Shrink Breakout?", "id": "Selongsong Percabangan Kabel Tiga." },
  { "en": "Apa Itu Cold Shrink Tube?", "id": "Karet Menyusut Tanpa Api." },
  { "en": "Kelebihan Cold Shrink Adalah?", "id": "Tekanan Konstan Ikuti Kabel." },
  { "en": "Apa Itu Partial Discharge Inception?", "id": "Tegangan Mulai Muncul PD." },
  { "en": "Apa Itu Tan Delta Tip Up?", "id": "Kenaikan Tan Delta Saat Tegangan Naik." },
  { "en": "Apa Itu Voltage Unbalance Factor?", "id": "Rasio Tegangan Negatif Positif." },
  { "en": "Batas Unbalance Tegangan Motor?", "id": "Maksimal 1 Persen." },
  { "en": "Akibat Unbalance 3 Persen Motor?", "id": "Suhu Motor Naik 25 Persen." },
  { "en": "Apa Itu Flicker Pst?", "id": "Short Term Flicker Severity." },
  { "en": "Apa Itu Flicker Plt?", "id": "Long Term Flicker Severity." },
  { "en": "Waktu Ukur Pst Adalah?", "id": "10 Menit." },
  { "en": "Waktu Ukur Plt Adalah?", "id": "2 Jam." },
  { "en": "Apa Itu Inter Area Oscillation?", "id": "Ayunan Daya Antar Wilayah." },
  { "en": "Frekuensi Inter Area Oscillation?", "id": "0,1 Sampai 1 Hertz." },
  { "en": "Apa Itu PSS (Power System Stabilizer)?", "id": "Peredam Osilasi Pada Generator." },
  { "en": "Apa Itu Load Frequency Control?", "id": "Menjaga Keseimbangan Daya Frekuensi." },
  { "en": "Apa Itu Area Control Error (ACE)?", "id": "Selisih Daya Nyata Dan Jadwal." },
  { "en": "Apa Itu Tie Line Bias?", "id": "Kontrol Aliran Daya Antar Area." },
  { "en": "Apa Itu Economic Dispatch?", "id": "Pembagian Beban Pembangkit Termurah." },
  { "en": "Apa Itu Unit Commitment?", "id": "Jadwal Nyala Mati Pembangkit." },
  { "en": "Apa Itu Reserve Margin?", "id": "Cadangan Daya Lebih Dari Beban." },
  { "en": "Apa Itu Loss Of Load Probability?", "id": "Peluang Beban Tidak Terlayani." },
  { "en": "Apa Itu N-1 Contingency?", "id": "Sistem Aman Jika 1 Alat Rusak." },
  { "en": "Apa Itu N-2 Contingency?", "id": "Sistem Aman Jika 2 Alat Rusak." },
  { "en": "Apa Itu Black Start Capability?", "id": "Kemampuan Nyala Tanpa Grid." },
  { "en": "Pembangkit Black Start Biasanya?", "id": "PLTA Atau Diesel Generator." },
  { "en": "Apa Itu Synchrophasor?", "id": "Pengukuran Fasa Sinkron GPS." },
  { "en": "Apa Itu PMU (Phasor Measurement Unit)?", "id": "Alat Ukur Synchrophasor Cepat." },
  { "en": "Kecepatan Sampling PMU Adalah?", "id": "30 Sampai 60 Sampel Detik." },
  { "en": "Apa Itu WAMS (Wide Area Monitoring)?", "id": "Sistem Pantau Grid Luas." },
  { "en": "Apa Itu Dynamic Line Rating?", "id": "Kapasitas Kabel Sesuai Cuaca." },
  { "en": "Saat Angin Kencang Kapasitas Kabel?", "id": "Meningkat Karena Pendinginan." },
  { "en": "Apa Itu Sag Monitor?", "id": "Alat Ukur Lendutan Kabel." },
  { "en": "Apa Itu Galloping Control?", "id": "Meredam Getaran Besar Kabel." },
  { "en": "Apa Itu Anti-Vibration Hammer?", "id": "Pemberat Peredam Getar Kabel." },
  { "en": "Apa Itu Spacer Damper?", "id": "Pemisah Kabel Bundle SUTET." },
  { "en": "Apa Itu Corona Ring Grading?", "id": "Meratakan Medan Listrik Isolator." },
  { "en": "Apa Itu ZnO Varistor Block?", "id": "Komponen Utama Surge Arrester." },
  { "en": "Apa Itu Counterpoise Wire?", "id": "Kawat Tanah Kaki Tower." },
  { "en": "Apa Itu Tower Footing Resistance?", "id": "Tahanan Kaki Menara Transmisi." },
  { "en": "Nilai Tahanan Kaki Tower Bagus?", "id": "Di Bawah 10 Ohm." },
  { "en": "Apa Itu Ground Wire OPGW?", "id": "Kawat Tanah Berisi Optik." },
  { "en": "Apa Itu Substation Automation?", "id": "Otomasi Gardu Induk Digital." },
  { "en": "Standar Komunikasi Gardu Modern?", "id": "IEC 61850." },
  { "en": "Apa Itu Restricted Earth Fault (REF)?", "id": "Proteksi Gangguan Tanah Terbatas Trafo." },
  { "en": "REF Melindungi Area Mana?", "id": "Antara CT Fasa Dan Netral." },
  { "en": "Apa Itu High Impedance REF?", "id": "Menggunakan Resistor Stabilisasi Seri." },
  { "en": "Apa Itu Low Impedance REF?", "id": "Menggunakan Algoritma Digital Komparasi." },
  { "en": "Apa Itu Harmonic Restraint?", "id": "Menahan Trip Saat Inrush Current." },
  { "en": "Harmonisa Keberapa Untuk Restraint?", "id": "Harmonisa Kedua Dan Kelima." },
  { "en": "Apa Itu CT Supervision Relay?", "id": "Deteksi Kabel CT Putus." },
  { "en": "Jika Kabel CT Putus Relay Akan?", "id": "Memblokir Fungsi Proteksi Differential." },
  { "en": "Apa Itu Trip Circuit Supervision?", "id": "Memantau Kesiapan Koil Pemutus." },
  { "en": "Kode ANSI Trip Supervision Adalah?", "id": "74TC." },
  { "en": "Apa Itu Breaker Failure Protection?", "id": "Trip Breaker Cadangan Jika Macet." },
  { "en": "Waktu Tunda Breaker Failure Adalah?", "id": "Sekitar 200 Sampai 300 Milidetik." },
  { "en": "Apa Itu Zone Selective Interlocking?", "id": "Koordinasi Cepat Antar Relay." },
  { "en": "Apa Itu Townsend Discharge Mechanism?", "id": "Teori Dadal Gas Avalance Elektron." },
  { "en": "Apa Itu Streamer Mechanism?", "id": "Teori Dadal Gas Kanal Plasma." },
  { "en": "Apa Itu Paschen Minimum?", "id": "Tegangan Tembus Terendah Gas." },
  { "en": "Apa Itu SF6 Gas Byproducts?", "id": "Bubuk Putih Beracun Sisa Arcing." },
  { "en": "Apa Itu Vacuum Arc?", "id": "Busur Api Uap Logam Kontak." },
  { "en": "Apa Itu Chopping Current Vacuum?", "id": "Pemutusan Arus Sebelum Nol Mutlak." },
  { "en": "Bahaya Chopping Current Adalah?", "id": "Tegangan Lebih Transient Tinggi." },
  { "en": "Apa Itu Multilevel Inverter?", "id": "Inverter Output Tegangan Bertingkat." },
  { "en": "Apa Itu NPC Inverter?", "id": "Neutral Point Clamped Inverter." },
  { "en": "Apa Itu Flying Capacitor Inverter?", "id": "Inverter Kapasitor Melayang Bertingkat." },
  { "en": "Apa Itu Cascaded H-Bridge?", "id": "Inverter H-Bridge Seri Bertingkat." },
  { "en": "Keunggulan Multilevel Inverter Adalah?", "id": "Harmonisa Rendah Tegangan Tinggi." },
  { "en": "Apa Itu THD Output Inverter?", "id": "Total Harmonic Distortion Arus." },
  { "en": "Apa Itu Space Vector PWM?", "id": "Modulasi Vektor Ruang Tiga Fasa." },
  { "en": "Apa Itu Third Harmonic Injection?", "id": "Menambah Tegangan Output Linear PWM." },
  { "en": "Berapa Kenaikan Tegangan Injeksi Harmonisa?", "id": "Sekitar 15 Persen." },
  { "en": "Apa Itu Dead Time Inverter?", "id": "Jeda Waktu Mencegah Shoot Through." },
  { "en": "Apa Itu Shoot Through Fault?", "id": "Hubung Singkat Atas Bawah Inverter." },
  { "en": "Apa Itu MQTT QoS 0?", "id": "Kirim Sekali Tanpa Konfirmasi." },
  { "en": "Apa Itu MQTT QoS 1?", "id": "Minimal Sekali Pasti Sampai." },
  { "en": "Apa Itu MQTT QoS 2?", "id": "Tepat Sekali Tanpa Duplikat." },
  { "en": "Apa Itu Retained Message MQTT?", "id": "Pesan Terakhir Disimpan Broker." },
  { "en": "Apa Itu Last Will Testament?", "id": "Pesan Otomatis Saat Offline." },
  { "en": "Apa Itu OPC UA Binary?", "id": "Format Data Biner Efisien." },
  { "en": "Apa Itu OPC UA XML?", "id": "Format Data Teks Terbaca." },
  { "en": "Apa Itu PubSub OPC UA?", "id": "Model Komunikasi Publish Subscribe." },
  { "en": "Apa Itu Time Sensitive Networking (TSN)?", "id": "Ethernet Standar Waktu Nyata." },
  { "en": "Apa Itu Network Jitter?", "id": "Variasi Waktu Kedatangan Paket." },
  { "en": "Apa Itu Latency Jaringan?", "id": "Waktu Tempuh Data Satu Arah." },
  { "en": "Apa Itu Round Trip Time?", "id": "Waktu Tempuh Data Bolak Balik." },
  { "en": "Apa Itu Bandwidth Utilization?", "id": "Persentase Pemakaian Kapasitas Kabel." },
  { "en": "Apa Itu Broadcast Storm?", "id": "Banjir Paket Data Melumpuhkan Jaringan." },
  { "en": "Apa Itu VLAN Tagging 802.1Q?", "id": "Menandai Paket Data Virtual LAN." },
  { "en": "Apa Itu Trunk Port Switch?", "id": "Membawa Banyak VLAN Satu Kabel." },
  { "en": "Apa Itu Access Port Switch?", "id": "Hanya Satu VLAN Perangkat Akhir." },
  { "en": "Apa Itu STP (Spanning Tree)?", "id": "Mencegah Loop Kabel Jaringan." },
  { "en": "Apa Itu RSTP (Rapid Spanning Tree)?", "id": "Pemulihan Loop Lebih Cepat." },
  { "en": "Apa Itu Solderability Test?", "id": "Uji Kemudahan Timah Menempel." },
  { "en": "Apa Itu Wetting Balance Test?", "id": "Uji Gaya Basah Solder." },
  { "en": "Apa Itu Ionic Contamination Test?", "id": "Uji Kebersihan Sisa Kimia PCB." },
  { "en": "Satuan Kontaminasi Ionik Adalah?", "id": "Microgram NaCl Ekuivalen." },
  { "en": "Apa Itu SIR Test PCB?", "id": "Surface Insulation Resistance Test." },
  { "en": "Tujuan SIR Test Adalah?", "id": "Uji Tahanan Isolasi Permukaan." },
  { "en": "Apa Itu Whisker Test?", "id": "Uji Pertumbuhan Kumis Timah." },
  { "en": "Apa Itu Drop Test Elektronik?", "id": "Uji Jatuh Ketahanan Mekanik." },
  { "en": "Apa Itu Thermal Shock Test?", "id": "Uji Perubahan Suhu Ekstrim Cepat." },
  { "en": "Apa Itu Vibration Test Random?", "id": "Uji Getaran Acak Simulasi Transportasi." },
  { "en": "Apa Itu HALT (Highly Accelerated Life Test)?", "id": "Uji Paksa Sampai Rusak." },
  { "en": "Apa Itu HASS (Stress Screening)?", "id": "Uji Saring Cacat Produksi." },
  { "en": "Apa Itu Load Flow Newton Raphson?", "id": "Metode Iterasi Aliran Daya." },
  { "en": "Apa Itu Load Flow Gauss Seidel?", "id": "Metode Iterasi Lambat Konvergen." },
  { "en": "Apa Itu Fast Decoupled Load Flow?", "id": "Metode Aliran Daya Cepat." },
  { "en": "Apa Itu Jacobian Matrix?", "id": "Matriks Turunan Parsial Aliran Daya." },
  { "en": "Apa Itu Slack Bus (Swing Bus)?", "id": "Bus Referensi Sudut Fasa Nol." },
  { "en": "Apa Itu Y-Bus Matrix?", "id": "Matriks Admitansi Sistem Tenaga." },
  { "en": "Apa Itu Z-Bus Matrix?", "id": "Matriks Impedansi Sistem Tenaga." },
  { "en": "Apa Itu Contingency Analysis?", "id": "Analisis Jika Komponen Rusak." },
  { "en": "Apa Itu State Estimation?", "id": "Memperkirakan Kondisi Sistem Nyata." },
  { "en": "Apa Itu Bad Data Detection?", "id": "Membuang Data Sensor Error." },
  { "en": "Apa Itu RTU Protocol DNP3?", "id": "Distributed Network Protocol Listrik." },
  { "en": "Apa Itu Protocol IEC 60870-5-104?", "id": "Telecontrol Lewat TCP IP." },
  { "en": "Apa Itu Protocol IEC 60870-5-101?", "id": "Telecontrol Lewat Serial." },
  { "en": "Apa Itu Interrogation Command?", "id": "Perintah Minta Semua Data." },
  { "en": "Apa Itu Spontaneous Transmission?", "id": "Kirim Data Saat Berubah Saja." },
  { "en": "Apa Itu Time Tagged Data?", "id": "Data Dengan Cap Waktu." },
  { "en": "Apa Itu Select Before Operate?", "id": "Konfirmasi Sebelum Eksekusi Perintah." },
  { "en": "Apa Itu Double Point Information?", "id": "Status Breaker 2 Bit." },
  { "en": "Status 00 Pada Double Point?", "id": "Intermediate Atau Error." },
  { "en": "Status 10 Pada Double Point?", "id": "Posisi Open Atau Off." },
  { "en": "Status 01 Pada Double Point?", "id": "Posisi Closed Atau On." },
  { "en": "Status 11 Pada Double Point?", "id": "Bad State Atau Error." },
  { "en": "Apa Itu Virtual Power Plant?", "id": "Gabungan Pembangkit Kecil Terintegrasi." },
  { "en": "Apa Itu Blockchain Energy?", "id": "Transaksi Energi Peer To Peer." },
  { "en": "Apa Itu Peer To Peer Trading?", "id": "Jual Beli Listrik Tetangga." },
  { "en": "Apa Itu Aggregator Listrik?", "id": "Pengumpul Daya Pembangkit Kecil." },
  { "en": "Apa Itu Ancillary Services?", "id": "Layanan Pendukung Stabilitas Grid." },
  { "en": "Apa Itu Frequency Regulation Service?", "id": "Jasa Menjaga Frekuensi Stabil." },
  { "en": "Apa Itu Spinning Reserve Service?", "id": "Jasa Cadangan Daya Siaga." },
  { "en": "Apa Itu Black Start Service?", "id": "Jasa Menyalakan Grid Padam." },
  { "en": "Apa Itu Demand Response Aggregator?", "id": "Pengumpul Penurunan Beban Pelanggan." },
  { "en": "Apa Itu Grid Inertia?", "id": "Kelembaman Mekanik Sistem Tenaga." },
  { "en": "Inersia Rendah Menyebabkan?", "id": "Frekuensi Mudah Berubah Drastis." },
  { "en": "PLTS Menyebabkan Grid Inertia?", "id": "Menjadi Lebih Rendah." },
  { "en": "Apa Itu Virtual Inertia?", "id": "Inersia Buatan Dari Inverter." },
  { "en": "Apa Itu Synthetic Inertia?", "id": "Respon Inverter Meniru Generator." },
  { "en": "Apa Itu APU Pesawat Terbang?", "id": "Auxiliary Power Unit Generator Ekor." },
  { "en": "Apa Itu RAT (Ram Air Turbine)?", "id": "Generator Darurat Tenaga Angin Pesawat." },
  { "en": "Apa Itu IDG (Integrated Drive Generator)?", "id": "Generator Utama Mesin Pesawat." },
  { "en": "Mengapa Listrik Pesawat 400Hz?", "id": "Mengurangi Berat Inti Besi Trafo." },
  { "en": "Apa Itu Fly By Wire?", "id": "Kendali Pesawat Sinyal Listrik Digital." },
  { "en": "Apa Itu ARINC 429?", "id": "Standar Komunikasi Data Avionik." },
  { "en": "Apa Itu Shore Connection Kapal?", "id": "Sambungan Listrik Darat Saat Sandar." },
  { "en": "Apa Itu Shaft Generator Kapal?", "id": "Generator Diputar Poros Baling Baling." },
  { "en": "Apa Itu ICCP Pada Kapal?", "id": "Proteksi Karat Arus Paksa Lambung." },
  { "en": "Apa Itu Electric Propulsion Kapal?", "id": "Penggerak Baling Baling Motor Listrik." },
  { "en": "Apa Itu Azipod Thruster?", "id": "Motor Listrik Pod Bawah Kapal." },
  { "en": "Apa Itu Track Circuit Kereta?", "id": "Deteksi Kereta Lewat Rel." },
  { "en": "Apa Itu Axle Counter Kereta?", "id": "Penghitung Jumlah Gandar Roda." },
  { "en": "Apa Itu Balise Eurobalise?", "id": "Transponder Posisi Di Bantalan Rel." },
  { "en": "Apa Itu Moving Block System?", "id": "Jarak Antar Kereta Berbasis Komunikasi." },
  { "en": "Apa Itu CBTC (Communication Based Train Control)?", "id": "Kendali Kereta Berbasis Komunikasi Radio." },
  { "en": "Apa Itu Deadman Switch Masinis?", "id": "Pedal Kewaspadaan Harus Ditekan Terus." },
  { "en": "Apa Itu Pantograph Carbon Strip?", "id": "Bahan Kontak Gesek Listrik Atas." },
  { "en": "Apa Itu Catenary Dropper?", "id": "Kawat Penggantung Kabel Kontak." },
  { "en": "Apa Itu Cascade Control?", "id": "Satu Kontroler Mengatur Kontroler Lain." },
  { "en": "Apa Itu Feedforward Control?", "id": "Antisipasi Gangguan Sebelum Error Terjadi." },
  { "en": "Apa Itu Ratio Control?", "id": "Menjaga Perbandingan Dua Aliran." },
  { "en": "Apa Itu Split Range Control?", "id": "Satu Output Mengatur Dua Valve." },
  { "en": "Apa Itu Override Control?", "id": "Mengambil Alih Kendali Saat Bahaya." },
  { "en": "Apa Itu Bump Test Tuning?", "id": "Uji Respon Step Manual." },
  { "en": "Apa Itu Quarter Amplitude Decay?", "id": "Metode Tuning Kestabilan Klasik." },
  { "en": "Apa Itu Self Tuning Controller?", "id": "Kontroler Mencari Parameter Sendiri." },
  { "en": "Apa Itu Gain Scheduling?", "id": "Ubah Parameter Sesuai Kondisi Operasi." },
  { "en": "Apa Itu Photopic Vision?", "id": "Penglihatan Mata Saat Terang." },
  { "en": "Apa Itu Scotopic Vision?", "id": "Penglihatan Mata Saat Gelap." },
  { "en": "Apa Itu Mesopic Vision?", "id": "Penglihatan Saat Cahaya Remang." },
  { "en": "Apa Itu Metamerism Cahaya?", "id": "Warna Terlihat Beda Di Lampu Beda." },
  { "en": "Apa Itu CCT 3000K?", "id": "Warna Cahaya Kuning Hangat." },
  { "en": "Apa Itu CCT 6500K?", "id": "Warna Cahaya Putih Siang." },
  { "en": "Apa Itu Candela Distribution Curve?", "id": "Grafik Sebaran Arah Cahaya Lampu." },
  { "en": "Apa Itu UGR (Unified Glare Rating)?", "id": "Indeks Kesilauan Cahaya Ruangan." },
  { "en": "Apa Itu Flicker Index?", "id": "Ukuran Kedipan Cahaya Lampu." },
  { "en": "Apa Itu Stroboscopic Effect?", "id": "Benda Putar Terlihat Diam." },
  { "en": "Apa Itu Clock Gating?", "id": "Mematikan Clock Modul Tak Terpakai." },
  { "en": "Apa Itu Power Gating?", "id": "Memutus Daya Blok Chip Tidur." },
  { "en": "Apa Itu Dark Silicon?", "id": "Area Chip Mati Hemat Panas." },
  { "en": "Apa Itu Dynamic Voltage Scaling?", "id": "Turunkan Tegangan Saat Beban Rendah." },
  { "en": "Apa Itu FinFET Transistor?", "id": "Transistor 3 Dimensi Sirip." },
  { "en": "Apa Itu Gate Oxide Breakdown?", "id": "Kerusakan Isolator Gate Transistor." },
  { "en": "Apa Itu Hot Carrier Injection?", "id": "Elektron Enerjik Merusak Oksida Gate." },
  { "en": "Apa Itu NBTI (Negative Bias Temperature Instability)?", "id": "Degradasi Transistor PMOS Akibat Suhu." },
  { "en": "Apa Itu ESD HBM (Human Body Model)?", "id": "Model Uji Listrik Statis Tubuh." },
  { "en": "Apa Itu ESD CDM (Charged Device Model)?", "id": "Model Uji Listrik Statis Alat." },
  { "en": "Apa Itu Latch Up CMOS?", "id": "Hubung Singkat Parasitik Internal Chip." },
  { "en": "Cara Mencegah Latch Up?", "id": "Gunakan Guard Ring Pada Layout." },
  { "en": "Apa Itu Antenna Effect VLSI?", "id": "Muatan Terkumpul Saat Fabrikasi Chip." },
  { "en": "Apa Itu Wafer Yield?", "id": "Persentase Chip Bagus Per Wafer." },
  { "en": "Apa Itu Binning Process?", "id": "Memilah Chip Berdasarkan Performa." },
  { "en": "Apa Itu Cleanroom ISO 5?", "id": "Sangat Bersih Debu Terkontrol." },
  { "en": "Apa Itu HEPA Filter?", "id": "Penyaring Udara Partikel Efisiensi Tinggi." },
  { "en": "Apa Itu Sticky Mat?", "id": "Keset Lengket Penangkap Debu Sepatu." },
  { "en": "Apa Itu Ionizer Bar?", "id": "Penetral Listrik Statis Udara." },
  { "en": "Apa Itu Wrist Strap Monitor?", "id": "Alat Pantau Gelang Statis Kontinyu." },
  { "en": "Apa Itu Smock Antistatis?", "id": "Jas Lab Bahan Konduktif." },
  { "en": "Apa Itu Surface Resistance Meter?", "id": "Alat Ukur Tahanan Permukaan ESD." },
  { "en": "Apa Itu Field Meter ESD?", "id": "Alat Ukur Potensial Listrik Statis." },
  { "en": "Apa Itu Tribocharging?", "id": "Listrik Statis Akibat Gesekan." },
  { "en": "Apa Itu Dissipative Material?", "id": "Bahan Mengalirkan Statis Perlahan." },
  { "en": "Apa Itu Conductive Material?", "id": "Bahan Mengalirkan Statis Cepat." },
  { "en": "Apa Itu Insulative Material?", "id": "Bahan Menahan Muatan Statis." },
  { "en": "Apa Itu Grounding Point ESD?", "id": "Titik Pusat Pembumian Meja Kerja." },
  { "en": "Apa Itu Four Point Probe?", "id": "Alat Ukur Resistivitas Wafer." },
  { "en": "Apa Itu Hall Effect Measurement?", "id": "Ukur Mobilitas Pembawa Muatan." },
  { "en": "Apa Itu Ellipsometry?", "id": "Ukur Ketebalan Lapisan Tipis Cahaya." },
  { "en": "Apa Itu SEM (Scanning Electron Microscope)?", "id": "Mikroskop Elektron Resolusi Tinggi." },
  { "en": "Apa Itu AFM (Atomic Force Microscope)?", "id": "Mikroskop Gaya Atom Permukaan." },
  { "en": "Apa Itu Wire Bonder?", "id": "Mesin Sambung Kawat Chip Emas." },
  { "en": "Apa Itu Die Attach Film?", "id": "Lembaran Perekat Chip Ke Substrat." },
  { "en": "Apa Itu Flip Chip Technology?", "id": "Chip Terbalik Langsung Ke PCB." },
  { "en": "Apa Itu Underfill Epoxy?", "id": "Lem Penguat Bawah Flip Chip." },
  { "en": "Apa Itu Through Silicon Via (TSV)?", "id": "Koneksi Tembus Vertikal Chip Tumpuk." },
  { "en": "Apa Itu 3D IC Stacking?", "id": "Menumpuk Chip Secara Vertikal." },
  { "en": "Apa Itu MEMS Gyroscope?", "id": "Sensor Gerak Mekanik Mikro." },
  { "en": "Apa Itu MEMS Microphone?", "id": "Mikrofon Chip Silikon Kecil." },
  { "en": "Apa Itu Piezoelectric Energy Harvesting?", "id": "Panen Energi Dari Getaran." },
  { "en": "Apa Itu RF Energy Harvesting?", "id": "Panen Energi Dari Sinyal Radio." },
  { "en": "Apa Itu Thermoelectric Generator (TEG)?", "id": "Ubah Panas Jadi Listrik." },
  { "en": "Apa Itu Seebeck Effect?", "id": "Beda Suhu Hasilkan Tegangan." },
  { "en": "Apa Itu Peltier Effect?", "id": "Arus Listrik Hasilkan Beda Suhu." },
  { "en": "Apa Itu Supercapacitor EDLC?", "id": "Electric Double Layer Capacitor." },
  { "en": "Apa Itu Pseudocapacitor?", "id": "Superkapasitor Reaksi Redoks Cepat." },
  { "en": "Apa Itu Hybrid Capacitor?", "id": "Gabungan Baterai Dan Kapasitor." },
  { "en": "Apa Itu Leakage Current Supercap?", "id": "Arus Bocor Saat Disimpan." },
  { "en": "Apa Itu Balancing Circuit Supercap?", "id": "Penyeimbang Tegangan Sel Seri." },
  { "en": "Apa Itu Maxwell Bridge?", "id": "Jembatan Ukur Induktansi." },
  { "en": "Apa Itu Schering Bridge?", "id": "Jembatan Ukur Kapasitansi Presisi." },
  { "en": "Apa Itu Hay Bridge?", "id": "Ukur Induktansi Q Tinggi." },
  { "en": "Apa Itu Anderson Bridge?", "id": "Modifikasi Maxwell Lebih Akurat." },
  { "en": "Apa Itu Wien Bridge Oscillator?", "id": "Osilator Sinus Frekuensi Audio." },
  { "en": "Apa Itu Harmonisa Urutan Positif?", "id": "Searah Putaran Medan Magnet Utama." },
  { "en": "Apa Itu Harmonisa Urutan Negatif?", "id": "Berlawanan Arah Putaran Medan Utama." },
  { "en": "Harmonisa Urutan Negatif Menyebabkan Apa?", "id": "Panas Berlebih Pada Rotor Motor." },
  { "en": "Apa Itu Harmonisa Urutan Nol?", "id": "Arus Fasa Sefasa Di Netral." },
  { "en": "Harmonisa Ke-3 Termasuk Urutan Apa?", "id": "Urutan Nol Zero Sequence." },
  { "en": "Harmonisa Ke-5 Termasuk Urutan Apa?", "id": "Urutan Negatif Negative Sequence." },
  { "en": "Harmonisa Ke-7 Termasuk Urutan Apa?", "id": "Urutan Positif Positive Sequence." },
  { "en": "Apa Itu Total Demand Distortion (TDD)?", "id": "Distorsi Harmonisa Terhadap Beban Puncak." },
  { "en": "Apa Itu Point of Common Coupling?", "id": "Titik Sambung Pelanggan Dan Grid." },
  { "en": "Apa Itu Passive Harmonic Filter?", "id": "Kombinasi Induktor Kapasitor Resonansi." },
  { "en": "Apa Itu Active Harmonic Filter?", "id": "Inverter Penyuntik Arus Kompensasi." },
  { "en": "Apa Itu Detuned Reactor Kapasitor?", "id": "Reaktor Mencegah Resonansi Harmonisa." },
  { "en": "Apa Itu K-Factor Rating Trafo?", "id": "Kemampuan Trafo Menahan Panas Harmonisa." },
  { "en": "Trafo K-13 Cocok Untuk Beban?", "id": "Beban Elektronik Data Center." },
  { "en": "Apa Itu Skin Effect Harmonisa?", "id": "Resistansi Kabel Naik Di Frekuensi Tinggi." },
  { "en": "Apa Itu Chopper Control Kereta?", "id": "Pengatur Tegangan DC Motor Traksi." },
  { "en": "Apa Itu GTO Thyristor Traksi?", "id": "Sakelar Daya Besar Kereta Lama." },
  { "en": "Apa Itu IGBT Traction Inverter?", "id": "Pengendali Motor AC Kereta Modern." },
  { "en": "Apa Itu Regenerative Braking Kereta?", "id": "Motor Jadi Generator Saat Mengerem." },
  { "en": "Energi Regeneratif Kereta Disalurkan Kemana?", "id": "Ke Jaringan Listrik Atau Resistor." },
  { "en": "Apa Itu Rheostatic Braking?", "id": "Energi Rem Dibuang Ke Resistor." },
  { "en": "Apa Itu Dynamic Braking Resistor?", "id": "Resistor Besar Di Atap Kereta." },
  { "en": "Apa Itu Deadman Pedal Kereta?", "id": "Pedal Keselamatan Masinis Wajib Tekan." },
  { "en": "Apa Itu ATP (Automatic Train Protection)?", "id": "Sistem Pengereman Otomatis Jika Overspeed." },
  { "en": "Apa Itu Balise Di Rel?", "id": "Transponder Pengirim Data Ke Kereta." },
  { "en": "Apa Itu Axle Counter?", "id": "Penghitung Gandar Roda Deteksi Kereta." },
  { "en": "Apa Itu Track Circuit?", "id": "Deteksi Kereta Menggunakan Rel Listrik." },
  { "en": "Apa Itu Third Rail System?", "id": "Rel Ketiga Penyuplai Listrik DC." },
  { "en": "Tegangan Third Rail Biasanya Berapa?", "id": "750 Volt DC." },
  { "en": "Apa Itu Overhead Catenary System?", "id": "Kabel Listrik Atas Kereta Api." },
  { "en": "Apa Itu Pantograf Double Arm?", "id": "Pantograf Dua Lengan Penyangga." },
  { "en": "Apa Itu Pantograf Single Arm?", "id": "Pantograf Satu Lengan Lebih Ringan." },
  { "en": "Apa Itu Hot Standby Redundancy?", "id": "Sistem Cadangan Aktif Siap Ganti." },
  { "en": "Apa Itu Cold Standby Redundancy?", "id": "Sistem Cadangan Mati Harus Dinyalakan." },
  { "en": "Apa Itu Voting Logic 2oo3?", "id": "Dua Dari Tiga Sensor Setuju." },
  { "en": "Apa Itu Fail-Safe System?", "id": "Rusak Menuju Kondisi Aman." },
  { "en": "Apa Itu SIL (Safety Integrity Level)?", "id": "Tingkat Keandalan Fungsi Keselamatan." },
  { "en": "SIL 4 Digunakan Untuk Apa?", "id": "Sistem Keselamatan Kereta Dan Nuklir." },
  { "en": "Apa Itu Watchdog Timer PLC?", "id": "Deteksi Jika Program PLC Macet." },
  { "en": "Apa Itu Force Value PLC?", "id": "Memaksa Nilai Input Output Software." },
  { "en": "Apa Itu Rung Ladder Diagram?", "id": "Baris Logika Pemrograman PLC." },
  { "en": "Apa Itu Normally Open (NO)?", "id": "Kontak Terbuka Saat Tidak Aktif." },
  { "en": "Apa Itu Normally Closed (NC)?", "id": "Kontak Tertutup Saat Tidak Aktif." },
  { "en": "Apa Itu Rising Edge Trigger?", "id": "Sinyal Aktif Saat Transisi Naik." },
  { "en": "Apa Itu Falling Edge Trigger?", "id": "Sinyal Aktif Saat Transisi Turun." },
  { "en": "Apa Itu Wafer Silikon?", "id": "Piringan Dasar Pembuatan Chip." },
  { "en": "Apa Itu Doping Semikonduktor?", "id": "Menambah Zat Pengotor Ubah Sifat." },
  { "en": "Apa Itu Tipe N Semikonduktor?", "id": "Kelebihan Elektron Pembawa Muatan." },
  { "en": "Apa Itu Tipe P Semikonduktor?", "id": "Kelebihan Hole Pembawa Muatan." },
  { "en": "Apa Itu Depletion Layer?", "id": "Daerah Kosong Muatan Di Sambungan." },
  { "en": "Apa Itu Forward Bias?", "id": "Arus Mengalir Lewat PN Junction." },
  { "en": "Apa Itu Reverse Bias?", "id": "Arus Diblokir PN Junction." },
  { "en": "Apa Itu Breakdown Voltage Dioda?", "id": "Tegangan Tembus Saat Reverse Bias." },
  { "en": "Apa Itu Miller Effect?", "id": "Kapasitansi Parasitik Basis Kolektor Transistor." },
  { "en": "Apa Itu Latch-Up CMOS?", "id": "Hubung Singkat Parasitik Internal Chip." },
  { "en": "Apa Itu Electromigration?", "id": "Perpindahan Atom Logam Akibat Arus." },
  { "en": "Apa Itu Moore's Law?", "id": "Jumlah Transistor Ganda Tiap 2 Tahun." },
  { "en": "Apa Itu SOI (Silicon On Insulator)?", "id": "Teknologi Chip Lapisan Isolator." },
  { "en": "Apa Itu Clean Room Fab?", "id": "Ruang Produksi Chip Bebas Debu." },
  { "en": "Apa Itu Photolithography?", "id": "Mencetak Pola Sirkuit Dengan Cahaya." },
  { "en": "Apa Itu Etching Proses?", "id": "Mengikis Material Tidak Terpakai." },
  { "en": "Apa Itu Ion Implantation?", "id": "Menembakkan Ion Doping Ke Wafer." },
  { "en": "Apa Itu Wire Bonding?", "id": "Menyambung Chip Ke Kaki Kemasan." },
  { "en": "Apa Itu Encapsulation?", "id": "Membungkus Chip Dengan Plastik Hitam." },
  { "en": "Apa Itu Yield Rate Chip?", "id": "Persentase Chip Bagus Per Wafer." },
  { "en": "Apa Itu Binning LED?", "id": "Memilah LED Berdasarkan Warna Terang." },
  { "en": "Apa Itu Bandgap Energy?", "id": "Energi Minimal Elektron Loncat Pita." },
  { "en": "Bandgap Silikon Adalah?", "id": "1,1 Elektron Volt." },
  { "en": "Bandgap Germanium Adalah?", "id": "0,66 Elektron Volt." },
  { "en": "Bandgap Gallium Nitride Adalah?", "id": "3,4 Elektron Volt." },
  { "en": "Apa Itu Wide Bandgap Semiconductor?", "id": "Tahan Tegangan Dan Suhu Tinggi." },
  { "en": "Contoh Wide Bandgap Material?", "id": "SiC Dan GaN." },
  { "en": "Apa Itu HEMT (High Electron Mobility Transistor)?", "id": "Transistor Cepat Untuk Frekuensi Tinggi." },
  { "en": "Apa Itu MESFET?", "id": "Metal Semiconductor Field Effect Transistor." },
  { "en": "Apa Itu Varactor Diode?", "id": "Dioda Kapasitor Variabel Tegangan." },
  { "en": "Apa Itu Tunnel Diode?", "id": "Dioda Efek Terowongan Kuantum." },
  { "en": "Apa Itu Gunn Diode?", "id": "Dioda Pembangkit Gelombang Mikro." },
  { "en": "Apa Itu PIN Diode?", "id": "Dioda Sakelar Frekuensi Radio." },
  { "en": "Apa Itu Schottky Diode?", "id": "Dioda Logam Semikonduktor Cepat." },
  { "en": "Tegangan Jatuh Schottky Diode?", "id": "Rendah Sekitar 0,3 Volt." },
  { "en": "Apa Itu TVS Diode?", "id": "Dioda Pelindung Lonjakan Tegangan." },
  { "en": "Apa Itu Zener Diode?", "id": "Dioda Penstabil Tegangan Reverse." },
  { "en": "Apa Itu Avalanche Photodiode?", "id": "Sensor Cahaya Sensitivitas Tinggi." },
  { "en": "Apa Itu Dark Current?", "id": "Arus Bocor Sensor Saat Gelap." },
  { "en": "Apa Itu Quantum Efficiency?", "id": "Efisiensi Konversi Foton Ke Elektron." },
  { "en": "Apa Itu Noise Equivalent Power?", "id": "Daya Cahaya Minimal Terdeteksi Sensor." },
  { "en": "Apa Itu Responsivity Sensor?", "id": "Arus Output Per Watt Cahaya." },
  { "en": "Apa Itu Hall Effect?", "id": "Beda Potensial Akibat Medan Magnet." },
  { "en": "Sensor Hall Effect Digunakan Untuk?", "id": "Ukur Arus Dan Posisi Putaran." },
  { "en": "Apa Itu Piezoelectric Effect?", "id": "Tekanan Menjadi Tegangan Listrik." },
  { "en": "Bahan Piezoelektrik Umum Adalah?", "id": "Kristal Kuarsa Dan Keramik PZT." },
  { "en": "Apa Itu Pyroelectric Effect?", "id": "Perubahan Suhu Menjadi Listrik." },
  { "en": "Sensor PIR Menggunakan Efek?", "id": "Pyroelectric Effect." },
  { "en": "Apa Itu Seebeck Effect?", "id": "Beda Suhu Menghasilkan Listrik." },
  { "en": "Termokopel Menggunakan Efek?", "id": "Seebeck Effect." },
  { "en": "Apa Itu Mismatch Loss Panel Surya?", "id": "Rugi Daya Akibat Karakteristik Beda." },
  { "en": "Apa Itu Albedo Effect Solar?", "id": "Pantulan Cahaya Dari Permukaan Tanah." },
  { "en": "Apa Itu Solar Zenith Angle?", "id": "Sudut Matahari Tegak Lurus Atas." },
  { "en": "Apa Itu Air Mass 1.5?", "id": "Standar Spektrum Cahaya Uji Panel." },
  { "en": "Apa Itu Soiling Loss Panel Surya?", "id": "Rugi Daya Akibat Debu Kotoran." },
  { "en": "Apa Itu ISO 15118 Charging?", "id": "Standar Komunikasi Charging Kendaraan Listrik." },
  { "en": "Apa Itu Plug And Charge?", "id": "Otentikasi Otomatis Tanpa Kartu RFID." },
  { "en": "Apa Itu Bidirectional Charging?", "id": "Pengisian Daya Dua Arah." },
  { "en": "Apa Itu Smart Charging Profile?", "id": "Jadwal Pengisian Hemat Biaya." },
  { "en": "Apa Itu EVSE (Electric Vehicle Supply Equipment) Controller?", "id": "Otak Pengendali Stasiun Pengisian." },
  { "en": "Apa Itu Sinyal Control Pilot PWM?", "id": "Sinyal Kontrol Arus Charging." },
  { "en": "Apa Itu Nilai Resistor Proximity Pilot?", "id": "Menentukan Kapasitas Arus Kabel." },
  { "en": "Apa Itu AGC (Automatic Generation Control)?", "id": "Pengatur Frekuensi Sistem Tenaga." },
  { "en": "Apa Itu ACE (Area Control Error)?", "id": "Selisih Daya Aktif Dan Frekuensi." },
  { "en": "Apa Itu Spinning Reserve?", "id": "Cadangan Daya Pembangkit Berputar." },
  { "en": "Apa Itu Cold Reserve?", "id": "Cadangan Daya Pembangkit Mati." },
  { "en": "Apa Itu Load Shedding Scheme?", "id": "Skema Pelepasan Beban Otomatis." },
  { "en": "Apa Itu UFR (Under Frequency Relay)?", "id": "Relay Proteksi Frekuensi Rendah." },
  { "en": "Apa Itu ROCOF (Rate Of Change Frequency)?", "id": "Laju Perubahan Frekuensi Per Detik." },
  { "en": "Apa Itu Power System Inertia?", "id": "Kelembaman Mekanik Rotor Generator." },
  { "en": "Apa Itu Grid Forming Inverter?", "id": "Inverter Membentuk Tegangan Frekuensi." },
  { "en": "Apa Itu Grid Following Inverter?", "id": "Inverter Mengikuti Tegangan Jala Jala." },
  { "en": "Apa Itu Anti Islanding Protection?", "id": "Mencegah Inverter Suplai Grid Mati." },
  { "en": "Apa Itu LVRT (Low Voltage Ride Through)?", "id": "Tahan Tegangan Turun Sesaat." },
  { "en": "Apa Itu HVRT (High Voltage Ride Through)?", "id": "Tahan Tegangan Naik Sesaat." },
  { "en": "Apa Itu Reactive Power Support?", "id": "Inverter Menyuntikkan Daya Reaktif." },
  { "en": "Apa Itu Volt Var Control?", "id": "Pengaturan Tegangan Berbasis Var." },
  { "en": "Apa Itu Frequency Watt Control?", "id": "Pengaturan Daya Aktif Berbasis Frekuensi." },
  { "en": "Apa Itu Ramp Rate Control?", "id": "Batasi Laju Kenaikan Daya." },
  { "en": "Apa Itu BESS (Battery Energy Storage System)?", "id": "Sistem Penyimpanan Energi Baterai." },
  { "en": "Apa Itu Peak Shaving?", "id": "Memotong Beban Puncak Listrik." },
  { "en": "Apa Itu Load Leveling?", "id": "Meratakan Beban Siang Malam." },
  { "en": "Apa Itu Frequency Regulation?", "id": "Menjaga Frekuensi Grid Stabil." },
  { "en": "Apa Itu Black Start Capability?", "id": "Kemampuan Start Tanpa Listrik Luar." },
  { "en": "Apa Itu SOH (State Of Health) Baterai?", "id": "Kondisi Kesehatan Sisa Umur Baterai." },
  { "en": "Apa Itu SOC (State Of Charge) Baterai?", "id": "Persentase Sisa Kapasitas Baterai." },
  { "en": "Apa Itu DOD (Depth Of Discharge)?", "id": "Kedalaman Pengosongan Baterai." },
  { "en": "Apa Itu Cycle Life Baterai?", "id": "Jumlah Siklus Cas Hingga Rusak." },
  { "en": "Apa Itu C-Rate Baterai?", "id": "Laju Arus Terhadap Kapasitas." },
  { "en": "Apa Itu Thermal Runaway Baterai?", "id": "Kenaikan Suhu Tak Terkendali." },
  { "en": "Apa Itu BMS (Battery Management System)?", "id": "Sistem Pengaman Dan Penyeimbang Baterai." },
  { "en": "Apa Itu Cell Balancing?", "id": "Menyamakan Tegangan Sel Baterai." },
  { "en": "Apa Itu Passive Balancing?", "id": "Buang Energi Sel Tinggi Resistor." },
  { "en": "Apa Itu Active Balancing?", "id": "Pindah Energi Ke Sel Rendah." },
  { "en": "Apa Itu LiFePO4 (Lithium Iron Phosphate)?", "id": "Jenis Baterai Lithium Aman." },
  { "en": "Apa Itu NMC (Nickel Manganese Cobalt)?", "id": "Jenis Baterai Padat Energi." },
  { "en": "Apa Itu LTO (Lithium Titanate Oxide)?", "id": "Jenis Baterai Tahan Lama." },
  { "en": "Apa Itu Solid State Battery?", "id": "Baterai Elektrolit Padat Aman." },
  { "en": "Apa Itu Supercapacitor Energy Storage?", "id": "Penyimpanan Energi Daya Tinggi Cepat." },
  { "en": "Apa Itu Flywheel Storage?", "id": "Penyimpanan Energi Kinetik Putaran." },
  { "en": "Apa Itu Pumped Hydro Storage?", "id": "Penyimpanan Energi Air Bendungan." },
  { "en": "Apa Itu CAES (Compressed Air Energy Storage)?", "id": "Penyimpanan Energi Udara Tekanan." },
  { "en": "Apa Itu Hydrogen Energy Storage?", "id": "Penyimpanan Energi Gas Hidrogen." },
  { "en": "Apa Itu Electrolyzer PEM?", "id": "Penghasil Hidrogen Membran Polimer." },
  { "en": "Apa Itu Fuel Cell PEM?", "id": "Pembangkit Listrik Bahan Bakar Hidrogen." },
  { "en": "Apa Itu Round Trip Efficiency?", "id": "Efisiensi Siklus Simpan Pakai." },
  { "en": "Apa Itu LCOS (Levelized Cost Of Storage)?", "id": "Biaya Rata Rata Penyimpanan Energi." },
  { "en": "Apa Itu Microgrid Controller?", "id": "Pengendali Sistem Listrik Mandiri." },
  { "en": "Apa Itu DER (Distributed Energy Resource)?", "id": "Sumber Energi Tersebar Kecil." },
  { "en": "Apa Itu VPP (Virtual Power Plant)?", "id": "Pembangkit Maya Terhubung Internet." },
  { "en": "Apa Itu Demand Response?", "id": "Pengurangan Beban Saat Puncak." },
  { "en": "Apa Itu Smart Meter?", "id": "Meteran Listrik Komunikasi Dua Arah." },
  { "en": "Apa Itu AMI (Advanced Metering Infrastructure)?", "id": "Jaringan Meter Infrastruktur Canggih." },
  { "en": "Apa Itu MDMS (Meter Data Management System)?", "id": "Sistem Manajemen Data Meter." },
  { "en": "Apa Itu HES (Head End System)?", "id": "Sistem Kepala Jaringan Meter." },
  { "en": "Apa Itu PLC (Power Line Carrier)?", "id": "Komunikasi Data Lewat Kabel Listrik." },
  { "en": "Apa Itu GPRS Communication?", "id": "Komunikasi Data Seluler GSM." },
  { "en": "Apa Itu RF Mesh Network?", "id": "Jaringan Radio Meter Ke Meter." },
  { "en": "Apa Itu Optical Port Meter?", "id": "Port Komunikasi Inframerah Meter." },
  { "en": "Apa Itu Tamper Detection?", "id": "Deteksi Perusakan Meter Listrik." },
  { "en": "Apa Itu Relay Latching Meter?", "id": "Relay Pemutus Arus Dalam Meter." },
  { "en": "Apa Itu Prepayment Meter?", "id": "Meter Listrik Bayar Di Muka." },
  { "en": "Apa Itu Postpayment Meter?", "id": "Meter Listrik Bayar Tagihan." },
  { "en": "Apa Itu TOU (Time Of Use) Tariff?", "id": "Tarif Listrik Berdasar Waktu." },
  { "en": "Apa Itu CPP (Critical Peak Pricing)?", "id": "Tarif Mahal Saat Beban Kritis." },
  { "en": "Apa Itu RTP (Real Time Pricing)?", "id": "Tarif Listrik Berubah Tiap Jam." },
  { "en": "Apa Itu Net Metering?", "id": "Tagihan Selisih Ekspor Impor." },
  { "en": "Apa Itu FIT (Feed In Tariff)?", "id": "Harga Jual Listrik Ke Grid." },
  { "en": "Apa Itu REC (Renewable Energy Certificate)?", "id": "Sertifikat Bukti Energi Hijau." },
  { "en": "Apa Itu Carbon Credit?", "id": "Kredit Emisi Karbon Diperdagangkan." },
  { "en": "Apa Itu Blue Hydrogen?", "id": "Hidrogen Dari Gas Alam Capture." },
  { "en": "Apa Itu Power To X?", "id": "Konversi Listrik Ke Bahan Bakar." },
  { "en": "Apa Itu Sector Coupling?", "id": "Integrasi Listrik Panas Transportasi." },
  { "en": "Apa Itu Electrification Ratio?", "id": "Rasio Akses Listrik Penduduk." },
  { "en": "Apa Itu SAIDI Index?", "id": "Durasi Padam Rata Rata." },
  { "en": "Apa Itu SAIFI Index?", "id": "Frekuensi Padam Rata Rata." },
  { "en": "Apa Itu ENS (Energy Not Supplied)?", "id": "Energi Tidak Tersalurkan." },
  { "en": "Apa Itu N-1 Contingency?", "id": "Sistem Aman Satu Alat Rusak." },
  { "en": "Apa Itu Power Quality Analyzer?", "id": "Alat Analisis Kualitas Daya." },
  { "en": "Apa Itu Flicker Meter?", "id": "Alat Ukur Kedipan Cahaya." },
  { "en": "Apa Itu Harmonic Analyzer?", "id": "Alat Ukur Kandungan Harmonisa." },
  { "en": "Apa Itu Transient Recorder?", "id": "Perekam Lonjakan Tegangan Cepat." },
  { "en": "Apa Itu Sag Swell Recorder?", "id": "Perekam Naik Turun Tegangan." },
  { "en": "Apa Itu Cache Hit?", "id": "Data Ditemukan Di Memori Cache." },
  { "en": "Apa Itu Cache Miss?", "id": "Data Tidak Ada Di Cache." },
  { "en": "Apa Itu MMU (Memory Management Unit)?", "id": "Pengatur Alamat Memori Virtual." },
  { "en": "Apa Itu Pipeline Hazard?", "id": "Konflik Saat Eksekusi Instruksi." },
  { "en": "Apa Itu Branch Prediction?", "id": "Menebak Arah Cabang Program." },
  { "en": "Apa Itu Volatile Memory?", "id": "Data Hilang Saat Listrik Mati." },
  { "en": "Apa Itu Non Volatile Memory?", "id": "Data Simpan Tanpa Listrik." },
  { "en": "Apa Itu SRAM (Static RAM)?", "id": "Memori Cepat Tanpa Refresh." },
  { "en": "Apa Itu DRAM (Dynamic RAM)?", "id": "Memori Padat Perlu Refresh." },
  { "en": "Apa Itu Flash Memory NAND?", "id": "Penyimpanan Data Massal Murah." },
  { "en": "Apa Itu Flash Memory NOR?", "id": "Penyimpanan Kode Program Cepat." },
  { "en": "Apa Itu Luminous Flux?", "id": "Total Cahaya Dipancarkan Lampu." },
  { "en": "Apa Itu Illuminance (Iluminansi)?", "id": "Cahaya Jatuh Per Meter Persegi." },
  { "en": "Apa Itu Luminance (Luminansi)?", "id": "Kecerahan Cahaya Dilihat Mata." },
  { "en": "Apa Itu Luminous Intensity?", "id": "Kuat Cahaya Ke Arah Tertentu." },
  { "en": "Apa Itu Coefficient Of Utilization?", "id": "Efisiensi Cahaya Sampai Bidang Kerja." },
  { "en": "Apa Itu Light Loss Factor?", "id": "Faktor Rugi Cahaya Total." },
  { "en": "Apa Itu Maintenance Factor Lampu?", "id": "Penurunan Cahaya Akibat Debu Umur." },
  { "en": "Apa Itu Glare Rating?", "id": "Indeks Kesilauan Cahaya Ruangan." },
  { "en": "Apa Itu Beam Angle Lampu?", "id": "Sudut Sebaran Cahaya Efektif." },
  { "en": "Apa Itu Cut Off Angle?", "id": "Sudut Cahaya Tidak Terlihat Silau." },
  { "en": "Apa Itu Flash Point Minyak Trafo?", "id": "Suhu Uap Minyak Menyala." },
  { "en": "Apa Itu Pour Point Minyak Trafo?", "id": "Suhu Minyak Mulai Membeku." },
  { "en": "Apa Itu Interfacial Tension Minyak?", "id": "Tegangan Permukaan Minyak Dan Air." },
  { "en": "Nilai Interfacial Tension Rendah Artinya?", "id": "Minyak Mengandung Banyak Kotoran." },
  { "en": "Apa Itu Acidity Number Minyak?", "id": "Kadar Asam Dalam Minyak Trafo." },
  { "en": "Apa Itu Water Content PPM?", "id": "Kadar Air Juta Bagian." },
  { "en": "Apa Itu Corrosive Sulfur?", "id": "Belerang Penyebab Karat Tembaga." },
  { "en": "Apa Itu PCB Dalam Minyak Trafo?", "id": "Polychlorinated Biphenyls Beracun." },
  { "en": "Apa Itu Noise Figure Receiver?", "id": "Rasio Kebisingan Sinyal Radio." },
  { "en": "Apa Itu Sensitivity Receiver?", "id": "Sinyal Terkecil Bisa Diterima." },
  { "en": "Apa Itu Selectivity Receiver?", "id": "Kemampuan Memilah Frekuensi Sinyal." },
  { "en": "Apa Itu Image Frequency?", "id": "Frekuensi Bayangan Pengganggu Mixer." },
  { "en": "Apa Itu Intermediate Frequency (IF)?", "id": "Frekuensi Menengah Hasil Mixer." },
  { "en": "Apa Itu Superheterodyne Receiver?", "id": "Penerima Ubah Frekuensi Ke IF." },
  { "en": "Apa Itu AGC (Automatic Gain Control)?", "id": "Penstabil Volume Suara Otomatis." },
  { "en": "Apa Itu Squelch Circuit?", "id": "Peredam Desis Saat Tanpa Sinyal." },
  { "en": "Apa Itu Soft Starter Bypass?", "id": "Kontaktor Langsung Setelah Motor Jalan." },
  { "en": "Apa Itu Soft Starter Ramp Up?", "id": "Waktu Tegangan Naik Bertahap." },
  { "en": "Apa Itu Kick Start Soft Starter?", "id": "Pulsa Tegangan Awal Torsi Tinggi." },
  { "en": "Apa Itu Current Limiting Fuse?", "id": "Sekering Pembatas Arus Hubung Singkat." },
  { "en": "Apa Itu Fuse Class gG?", "id": "Sekering Kabel Penggunaan Umum." },
  { "en": "Apa Itu Fuse Class aM?", "id": "Sekering Khusus Motor Listrik." },
  { "en": "Apa Itu Fuse Class gR?", "id": "Sekering Semikonduktor Cepat." },
  { "en": "Apa Itu Luenberger Observer?", "id": "Estimator State Sistem Deterministik." },
  { "en": "Apa Itu Lyapunov Stability?", "id": "Kriteria Kestabilan Energi Sistem." },
  { "en": "Apa Itu Controllability Matrix?", "id": "Cek Apakah Sistem Bisa Dikendalikan." },
  { "en": "Apa Itu Observability Matrix?", "id": "Cek Apakah State Bisa Diukur." },
  { "en": "Apa Itu Pole Placement?", "id": "Menggeser Kutub Kestabilan Sistem." },
  { "en": "Apa Itu Zero Order Hold?", "id": "Menahan Nilai Sinyal Diskrit." },
  { "en": "Apa Itu First Order Hold?", "id": "Interpolasi Linier Antar Sampel." },
  { "en": "Apa Itu State Variable?", "id": "Variabel Penentu Kondisi Sistem." },
  { "en": "Apa Itu MIMO System Control?", "id": "Multi Input Multi Output." },
  { "en": "Apa Itu SISO System Control?", "id": "Single Input Single Output." },
  { "en": "Apa Itu Actuator Saturation?", "id": "Output Aktuator Mentok Maksimum." },
  { "en": "Apa Itu Integral Windup?", "id": "Error Akumulasi Saat Saturasi." },
  { "en": "Apa Itu Anti Windup Strategy?", "id": "Menghentikan Integral Saat Jenuh." },
  { "en": "Apa Itu IEC 60068 Environmental Test?", "id": "Standar Uji Lingkungan Elektronik." },
  { "en": "Apa Itu IEC 61000 EMC Standard?", "id": "Standar Kompatibilitas Elektromagnetik." },
  { "en": "Apa Itu IEC 60529 IP Code?", "id": "Standar Kode Ingress Protection." },
  { "en": "Apa Itu NEMA Type 1?", "id": "Enclosure Indoor Umum." },
  { "en": "Apa Itu NEMA Type 3R?", "id": "Enclosure Outdoor Tahan Hujan." },
  { "en": "Apa Itu NEMA Type 4X?", "id": "Enclosure Tahan Air Dan Korosi." },
  { "en": "Apa Itu NEMA Type 12?", "id": "Enclosure Tahan Debu Industri." },
  { "en": "Apa Itu Thermal Overload Class 10?", "id": "Trip Dalam 10 Detik." },
  { "en": "Apa Itu Thermal Overload Class 20?", "id": "Trip Dalam 20 Detik." },
  { "en": "Apa Itu Trip Class 10A?", "id": "Trip Cepat Di Bawah 10 Detik." },
  { "en": "Apa Itu Buchholz Relay Alarm?", "id": "Peringatan Awal Gas Trafo." },
  { "en": "Apa Itu Buchholz Relay Trip?", "id": "Pemutusan Akibat Semburan Minyak." },
  { "en": "Apa Itu Jansen Tap Changer?", "id": "Mekanisme On Load Tap Changer." },
  { "en": "Apa Itu Diverter Switch Trafo?", "id": "Sakelar Pemindah Tap Berbeban." },
  { "en": "Apa Itu Transition Resistor Trafo?", "id": "Peredam Arus Saat Pindah Tap." },
  { "en": "Apa Itu Vacuum Tap Changer?", "id": "Pemutus Tap Dalam Botol Vakum." },
  { "en": "Apa Itu Off Circuit Tap Changer?", "id": "Pindah Tap Saat Trafo Mati." },
  { "en": "Apa Itu Tap Position Indicator?", "id": "Penunjuk Posisi Tap Trafo." },
  { "en": "Apa Itu Automatic Voltage Regulating Relay?", "id": "Relay Pengatur Tap Otomatis." },
  { "en": "Apa Itu Line Drop Compensation?", "id": "Kompensasi Tegangan Ujung Jaringan." },
  { "en": "Apa Itu Parallel Operation Trafo?", "id": "Kerja Dua Trafo Bersamaan." },
  { "en": "Syarat Paralel Trafo Adalah?", "id": "Vektor Grup Dan Tegangan Sama." },
  { "en": "Apa Itu Circulating Current Trafo?", "id": "Arus Putar Antar Trafo Paralel." },
  { "en": "Apa Itu Master Follower Control?", "id": "Satu Trafo Ikut Tap Master." },
  { "en": "Apa Itu Independent Control Trafo?", "id": "Tiap Trafo Atur Tap Sendiri." },
  { "en": "Apa Itu Hall Effect Vane Sensor?", "id": "Sensor Posisi Celah Besi." },
  { "en": "Apa Itu Gear Tooth Sensor?", "id": "Sensor Kecepatan Gigi Besi." },
  { "en": "Apa Itu Magnetic Pickup Sensor?", "id": "Sensor Pasif Kecepatan Putar." },
  { "en": "Apa Itu Resolver Digital Converter?", "id": "Ubah Sinyal Resolver Ke Digital." },
  { "en": "Apa Itu LVDT Signal Conditioner?", "id": "Pengolah Sinyal Sensor LVDT." },
  { "en": "Apa Itu Piezoelectric Accelerometer?", "id": "Sensor Getaran Kristal Piezo." },
  { "en": "Apa Itu IEPE Sensor Standard?", "id": "Integrated Electronics Piezo Electric." },
  { "en": "Apa Itu Charge Amplifier?", "id": "Penguat Sinyal Muatan Piezo." },
  { "en": "Apa Itu Eddy Current Probe?", "id": "Sensor Getaran Poros Berputar." },
  { "en": "Apa Itu Proximity Probe Gap?", "id": "Jarak Celah Sensor Eddy Current." },
  { "en": "Apa Itu Keyphasor Sensor?", "id": "Sensor Referensi Fasa Putaran." },
  { "en": "Apa Itu Seismic Vibration Sensor?", "id": "Sensor Getaran Casing Mesin." },
  { "en": "Apa Itu 4-20mA Loop Powered?", "id": "Alat Daya Dari Kabel Sinyal." },
  { "en": "Apa Itu 3-Wire Transmitter?", "id": "Kabel Power Dan Sinyal Terpisah." },
  { "en": "Apa Itu Smart Positioner Valve?", "id": "Pengatur Katup Digital Presisi." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
