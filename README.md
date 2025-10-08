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


    { "en": "Kata Baku Dari 'Partition'?", "id": "Partisi" },
    { "en": "Kata Baku Dari 'Party'?", "id": "Pesta" },
    { "en": "Kata Baku Dari 'Pass'?", "id": "Lulus" },
    { "en": "Kata Baku Dari 'Passage'?", "id": "Lorong" },
    { "en": "Kata Baku Dari 'Passenger'?", "id": "Penumpang" },
    { "en": "Kata Baku Dari 'Passion'?", "id": "Gairah" },
    { "en": "Kata Baku Dari 'Past'?", "id": "Masa Lalu" },
    { "en": "Kata Baku Dari 'Pasta'?", "id": "Pasta" },
    { "en": "Kata Baku Dari 'Paste'?", "id": "Tempel" },
    { "en": "Kata Baku Dari 'Pastry'?", "id": "Kue" },
    { "en": "Kata Baku Dari 'Pat'?", "id": "Tepukan" },
    { "en": "Kata Baku Dari 'Patch'?", "id": "Tambalan" },
    { "en": "Kata Baku Dari 'Patent'?", "id": "Paten" },
    { "en": "Kata Baku Dari 'Path'?", "id": "Jalur" },
    { "en": "Kata Baku Dari 'Patience'?", "id": "Kesabaran" },
    { "en": "Kata Baku Dari 'Patriot'?", "id": "Patriot" },
    { "en": "Kata Baku Dari 'Patrol'?", "id": "Patroli" },
    { "en": "Kata Baku Dari 'Patron'?", "id": "Pelindung" },
    { "en": "Kata Baku Dari 'Paw'?", "id": "Cakar" },
    { "en": "Kata Baku Dari 'Pawn'?", "id": "Bidak" },
    { "en": "Kata Baku Dari 'Pay'?", "id": "Bayar" },
    { "en": "Kata Baku Dari 'Payment'?", "id": "Pembayaran" },
    { "en": "Kata Baku Dari 'Pea'?", "id": "Kacang Polong" },
    { "en": "Kata Baku Dari 'Peace'?", "id": "Perdamaian" },
    { "en": "Kata Baku Dari 'Peach'?", "id": "Persik" },
    { "en": "Kata Baku Dari 'Peacock'?", "id": "Merak" },
    { "en": "Kata Baku Dari 'Peak'?", "id": "Puncak" },
    { "en": "Kata Baku Dari 'Peanut'?", "id": "Kacang Tanah" },
    { "en": "Kata Baku Dari 'Pear'?", "id": "Pir" },
    { "en": "Kata Baku Dari 'Pearl'?", "id": "Mutiara" },
    { "en": "Kata Baku Dari 'Peasant'?", "id": "Petani" },
    { "en": "Kata Baku Dari 'Pebble'?", "id": "Kerikil" },
    { "en": "Kata Baku Dari 'Pecan'?", "id": "Pecan" },
    { "en": "Kata Baku Dari 'Pedestrian'?", "id": "Pejalan Kaki" },
    { "en": "Kata Baku Dari 'Peel'?", "id": "Kupas" },
    { "en": "Kata Baku Dari 'Peer'?", "id": "Rekan" },
    { "en": "Kata Baku Dari 'Peg'?", "id": "Pasak" },
    { "en": "Kata Baku Dari 'Pelican'?", "id": "Pelikan" },
    { "en": "Kata Baku Dari 'Pellet'?", "id": "Pelet" },
    { "en": "Kata Baku Dari 'Pelt'?", "id": "Kulit Binatang" },
    { "en": "Kata Baku Dari 'Pelvis'?", "id": "Panggul" },
    { "en": "Kata Baku Dari 'Pen'?", "id": "Pena" },
    { "en": "Kata Baku Dari 'Pendant'?", "id": "Liontin" },
    { "en": "Kata Baku Dari 'Pendulum'?", "id": "Bandul" },
    { "en": "Kata Baku Dari 'Penguin'?", "id": "Pinguin" },
    { "en": "Kata Baku Dari 'Peninsula'?", "id": "Semenanjung" },
    { "en": "Kata Baku Dari 'Penis'?", "id": "Penis" },
    { "en": "Kata Baku Dari 'Pentagon'?", "id": "Pentagon" },
    { "en": "Kata Baku Dari 'People'?", "id": "Orang" },
    { "en": "Kata Baku Dari 'Pepper'?", "id": "Lada" },
    { "en": "Kata Baku Dari 'Peppermint'?", "id": "Permen" },
    { "en": "Kata Baku Dari 'Per'?", "id": "Per" },
    { "en": "Kata Baku Dari 'Perch'?", "id": "Bertengger" },
    { "en": "Kata Baku Dari 'Perfect'?", "id": "Sempurna" },
    { "en": "Kata Baku Dari 'Performance'?", "id": "Performa" },
    { "en": "Kata Baku Dari 'Perhaps'?", "id": "Mungkin" },
    { "en": "Kata Baku Dari 'Peril'?", "id": "Bahaya" },
    { "en": "Kata Baku Dari 'Perimeter'?", "id": "Perimeter" },
    { "en": "Kata Baku Dari 'Period'?", "id": "Periode" },
    { "en": "Kata Baku Dari 'Perjury'?", "id": "Sumpah Palsu" },
    { "en": "Kata Baku Dari 'Permission'?", "id": "Izin" },
    { "en": "Kata Baku Dari 'Permit'?", "id": "Izin" },
    { "en": "Kata Baku Dari 'Perpendicular'?", "id": "Tegak Lurus" },
    { "en": "Kata Baku Dari 'Persecution'?", "id": "Penganiayaan" },
    { "en": "Kata Baku Dari 'Persistence'?", "id": "Kegigihan" },
    { "en": "Kata Baku Dari 'Person'?", "id": "Orang" },
    { "en": "Kata Baku Dari 'Personal'?", "id": "Pribadi" },
    { "en": "Kata Baku Dari 'Personality'?", "id": "Kepribadian" },
    { "en": "Kata Baku Dari 'Persuasion'?", "id": "Bujukan" },
    { "en": "Kata Baku Dari 'Pest'?", "id": "Hama" },
    { "en": "Kata Baku Dari 'Pet'?", "id": "Hewan Peliharaan" },
    { "en": "Kata Baku Dari 'Petal'?", "id": "Kelopak" },
    { "en": "Kata Baku Dari 'Petition'?", "id": "Petisi" },
    { "en": "Kata Baku Dari 'Petty'?", "id": "Kecil" },
    { "en": "Kata Baku Dari 'Phantom'?", "id": "Hantu" },
    { "en": "Kata Baku Dari 'Pharmacist'?", "id": "Apoteker" },
    { "en": "Kata Baku Dari 'Phase'?", "id": "Fase" },
    { "en": "Kata Baku Dari 'Pheasant'?", "id": "Ayam Pegar" },
    { "en": "Kata Baku Dari 'Phenomenon'?", "id": "Fenomena" },
    { "en": "Kata Baku Dari 'Philanthropy'?", "id": "Filantropi" },
    { "en": "Kata Baku Dari 'Philosophy'?", "id": "Filsafat" },
    { "en": "Kata Baku Dari 'Phobia'?", "id": "Fobia" },
    { "en": "Kata Baku Dari 'Phone'?", "id": "Telepon" },
    { "en": "Kata Baku Dari 'Photo'?", "id": "Foto" },
    { "en": "Kata Baku Dari 'Photographer'?", "id": "Fotografer" },
    { "en": "Kata Baku Dari 'Photography'?", "id": "Fotografi" },
    { "en": "Kata Baku Dari 'Phrase'?", "id": "Frasa" },
    { "en": "Kata Baku Dari 'Physical'?", "id": "Fisik" },
    { "en": "Kata Baku Dari 'Physician'?", "id": "Dokter" },
    { "en": "Kata Baku Dari 'Physics'?", "id": "Fisika" },
    { "en": "Kata Baku Dari 'Pianist'?", "id": "Pianis" },
    { "en": "Kata Baku Dari 'Piano'?", "id": "Piano" },
    { "en": "Kata Baku Dari 'Pick'?", "id": "Pilih" },
    { "en": "Kata Baku Dari 'Pickle'?", "id": "Acar" },
    { "en": "Kata Baku Dari 'Picnic'?", "id": "Piknik" },
    { "en": "Kata Baku Dari 'Picture'?", "id": "Gambar" },
    { "en": "Kata Baku Dari 'Piece'?", "id": "Potongan" },
    { "en": "Kata Baku Dari 'Pig'?", "id": "Babi" },
    { "en": "Kata Baku Dari 'Pigeon'?", "id": "Merpati" },
    { "en": "Kata Baku Dari 'Pigment'?", "id": "Pigmen" },
    { "en": "Kata Baku Dari 'Pile'?", "id": "Tumpukan" },
    { "en": "Kata Baku Dari 'Pilgrim'?", "id": "Peziarah" },
    { "en": "Kata Baku Dari 'Pill'?", "id": "Pil" },
    { "en": "Kata Baku Dari 'Pillar'?", "id": "Pilar" },
    { "en": "Kata Baku Dari 'Pillow'?", "id": "Bantal" },
    { "en": "Kata Baku Dari 'Pilot'?", "id": "Pilot" },
    { "en": "Kata Baku Dari 'Pimple'?", "id": "Jerawat" },
    { "en": "Kata Baku Dari 'Pin'?", "id": "Pin" },
    { "en": "Kata Baku Dari 'Pine'?", "id": "Pinus" },
    { "en": "Kata Baku Dari 'Pink'?", "id": "Merah Muda" },
    { "en": "Kata Baku Dari 'Pioneer'?", "id": "Pionir" },
    { "en": "Kata Baku Dari 'Pipe'?", "id": "Pipa" },
    { "en": "Kata Baku Dari 'Pirate'?", "id": "Bajak Laut" },
    { "en": "Kata Baku Dari 'Piston'?", "id": "Piston" },
    { "en": "Kata Baku Dari 'Pitch'?", "id": "Nada" },
    { "en": "Kata Baku Dari 'Pitcher'?", "id": "Kendi" },
    { "en": "Kata Baku Dari 'Pity'?", "id": "Kasihan" },
    { "en": "Kata Baku Dari 'Pivot'?", "id": "Poros" },
    { "en": "Kata Baku Dari 'Pizza'?", "id": "Pizza" },
    { "en": "Kata Baku Dari 'Place'?", "id": "Tempat" },
    { "en": "Kata Baku Dari 'Placenta'?", "id": "Plasenta" },
    { "en": "Kata Baku Dari 'Plain'?", "id": "Polos" },
    { "en": "Kata Baku Dari 'Plaintiff'?", "id": "Penggugat" },
    { "en": "Kata Baku Dari 'Plan'?", "id": "Rencana" },
    { "en": "Kata Baku Dari 'Plane'?", "id": "Pesawat" },
    { "en": "Kata Baku Dari 'Plankton'?", "id": "Plankton" },
    { "en": "Kata Baku Dari 'Plant'?", "id": "Tanaman" },
    { "en": "Kata Baku Dari 'Plantation'?", "id": "Perkebunan" },
    { "en": "Kata Baku Dari 'Plaque'?", "id": "Plak" },
    { "en": "Kata Baku Dari 'Plasma'?", "id": "Plasma" },
    { "en": "Kata Baku Dari 'Plastic'?", "id": "Plastik" },
    { "en": "Kata Baku Dari 'Plate'?", "id": "Piring" },
    { "en": "Kata Baku Dari 'Player'?", "id": "Pemain" },
    { "en": "Kata Baku Dari 'Playground'?", "id": "Taman Bermain" },
    { "en": "Kata Baku Dari 'Plea'?", "id": "Permohonan" },
    { "en": "Kata Baku Dari 'Pleasant'?", "id": "Menyenangkan" },
    { "en": "Kata Baku Dari 'Please'?", "id": "Tolong" },
    { "en": "Kata Baku Dari 'Pleasure'?", "id": "Kesenangan" },
    { "en": "Kata Baku Dari 'Pledge'?", "id": "Janji" },
    { "en": "Kata Baku Dari 'Pliers'?", "id": "Tang" },
    { "en": "Kata Baku Dari 'Plough'?", "id": "Bajak" },
    { "en": "Kata Baku Dari 'Plug'?", "id": "Steker" },
    { "en": "Kata Baku Dari 'Plum'?", "id": "Prem" },
    { "en": "Kata Baku Dari 'Plumber'?", "id": "Tukang Ledeng" },
    { "en": "Kata Baku Dari 'Plume'?", "id": "Jambul" },
    { "en": "Kata Baku Dari 'Plump'?", "id": "Tembam" },
    { "en": "Kata Baku Dari 'Plunder'?", "id": "Jarah" },
    { "en": "Kata Baku Dari 'Plunge'?", "id": "Terjun" },
    { "en": "Kata Baku Dari 'Plywood'?", "id": "Kayu Lapis" },
    { "en": "Kata Baku Dari 'Pneumonia'?", "id": "Pneumonia" },
    { "en": "Kata Baku Dari 'Poet'?", "id": "Penyair" },
    { "en": "Kata Baku Dari 'Poetry'?", "id": "Puisi" },
    { "en": "Kata Baku Dari 'Point'?", "id": "Poin" },
    { "en": "Kata Baku Dari 'Poison'?", "id": "Racun" },
    { "en": "Kata Baku Dari 'Poker'?", "id": "Poker" },
    { "en": "Kata Baku Dari 'Polar'?", "id": "Kutub" },
    { "en": "Kata Baku Dari 'Pole'?", "id": "Tiang" },
    { "en": "Kata Baku Dari 'Police'?", "id": "Polisi" },
    { "en": "Kata Baku Dari 'Policy'?", "id": "Kebijakan" },
    { "en": "Kata Baku Dari 'Polish'?", "id": "Poles" },
    { "en": "Kata Baku Dari 'Polite'?", "id": "Sopan" },
    { "en": "Kata Baku Dari 'Politician'?", "id": "Politisi" },
    { "en": "Kata Baku Dari 'Politics'?", "id": "Politik" },
    { "en": "Kata Baku Dari 'Pollution'?", "id": "Polusi" },
    { "en": "Kata Baku Dari 'Polo'?", "id": "Polo" },
    { "en": "Kata Baku Dari 'Polygon'?", "id": "Poligon" },
    { "en": "Kata Baku Dari 'Pond'?", "id": "Kolam" },
    { "en": "Kata Baku Dari 'Pony'?", "id": "Kuda Poni" },
    { "en": "Kata Baku Dari 'Pool'?", "id": "Kolam" },
    { "en": "Kata Baku Dari 'Popcorn'?", "id": "Berondong Jagung" },
    { "en": "Kata Baku Dari 'Population'?", "id": "Populasi" },
    { "en": "Kata Baku Dari 'Pork'?", "id": "Daging Babi" },
    { "en": "Kata Baku Dari 'Port'?", "id": "Pelabuhan" },
    { "en": "Kata Baku Dari 'Porter'?", "id": "Porter" },
    { "en": "Kata Baku Dari 'Position'?", "id": "Posisi" },
    { "en": "Kata Baku Dari 'Possession'?", "id": "Kepemilikan" },
    { "en": "Kata Baku Dari 'Possibility'?", "id": "Kemungkinan" },
    { "en": "Kata Baku Dari 'Postage'?", "id": "Prangko" },
    { "en": "Kata Baku Dari 'Poster'?", "id": "Poster" },
    { "en": "Kata Baku Dari 'Pot'?", "id": "Pot" },
    { "en": "Kata Baku Dari 'Potato'?", "id": "Kentang" },
    { "en": "Kata Baku Dari 'Potential'?", "id": "Potensi" },
    { "en": "Kata Baku Dari 'Pottery'?", "id": "Tembikar" },
    { "en": "Kata Baku Dari 'Pouch'?", "id": "Kantung" },
    { "en": "Kata Baku Dari 'Poultry'?", "id": "Unggas" },
    { "en": "Kata Baku Dari 'Pound'?", "id": "Pon" },
    { "en": "Kata Baku Dari 'Pour'?", "id": "Tuang" },
    { "en": "Kata Baku Dari 'Poverty'?", "id": "Kemiskinan" },
    { "en": "Kata Baku Dari 'Powder'?", "id": "Bubuk" },
    { "en": "Kata Baku Dari 'Power'?", "id": "Daya" },
    { "en": "Kata Baku Dari 'Practice'?", "id": "Latihan" },
    { "en": "Kata Baku Dari 'Praise'?", "id": "Pujian" },
    { "en": "Kata Baku Dari 'Prank'?", "id": "Lelucon" },
    { "en": "Kata Baku Dari 'Prawn'?", "id": "Udang" },
    { "en": "Kata Baku Dari 'Pray'?", "id": "Berdoa" },
    { "en": "Kata Baku Dari 'Prayer'?", "id": "Doa" },
    { "en": "Kata Baku Dari 'Precaution'?", "id": "Pencegahan" },
    { "en": "Kata Baku Dari 'Precious'?", "id": "Berharga" },
    { "en": "Kata Baku Dari 'Precipitation'?", "id": "Presipitasi" },
    { "en": "Kata Baku Dari 'Precise'?", "id": "Tepat" },
    { "en": "Kata Baku Dari 'Precision'?", "id": "Presisi" },
    { "en": "Kata Baku Dari 'Predator'?", "id": "Predator" },
    { "en": "Kata Baku Dari 'Prediction'?", "id": "Prediksi" },
    { "en": "Kata Baku Dari 'Preface'?", "id": "Prakata" },
    { "en": "Kata Baku Dari 'Preference'?", "id": "Preferensi" },
    { "en": "Kata Baku Dari 'Prejudice'?", "id": "Prasangka" },
    { "en": "Kata Baku Dari 'Preliminary'?", "id": "Pendahuluan" },
    { "en": "Kata Baku Dari 'Premier'?", "id": "Perdana Menteri" },
    { "en": "Kata Baku Dari 'Premium'?", "id": "Premium" },
    { "en": "Kata Baku Dari 'Preparation'?", "id": "Persiapan" },
    { "en": "Kata Baku Dari 'Prescription'?", "id": "Resep" },
    { "en": "Kata Baku Dari 'Presence'?", "id": "Kehadiran" },
    { "en": "Kata Baku Dari 'Present'?", "id": "Kini" },
    { "en": "Kata Baku Dari 'Presentation'?", "id": "Presentasi" },
    { "en": "Kata Baku Dari 'Preservation'?", "id": "Pengawetan" },
    { "en": "Kata Baku Dari 'President'?", "id": "Presiden" },
    { "en": "Kata Baku Dari 'Press'?", "id": "Pers" },
    { "en": "Kata Baku Dari 'Pressure'?", "id": "Tekanan" },
    { "en": "Kata Baku Dari 'Prestige'?", "id": "Prestise" },
    { "en": "Kata Baku Dari 'Pretend'?", "id": "Pura-pura" },
    { "en": "Kata Baku Dari 'Pretty'?", "id": "Cantik" },
    { "en": "Kata Baku Dari 'Prevention'?", "id": "Pencegahan" },
    { "en": "Kata Baku Dari 'Prey'?", "id": "Mangsa" },
    { "en": "Kata Baku Dari 'Price'?", "id": "Harga" },
    { "en": "Kata Baku Dari 'Pride'?", "id": "Kebanggaan" },
    { "en": "Kata Baku Dari 'Priest'?", "id": "Pendeta" },
    { "en": "Kata Baku Dari 'Primary'?", "id": "Primer" },
    { "en": "Kata Baku Dari 'Primate'?", "id": "Primata" },
    { "en": "Kata Baku Dari 'Prime'?", "id": "Utama" },
    { "en": "Kata Baku Dari 'Prince'?", "id": "Pangeran" },
    { "en": "Kata Baku Dari 'Princess'?", "id": "Putri" },
    { "en": "Kata Baku Dari 'Principal'?", "id": "Kepala Sekolah" },
    { "en": "Kata Baku Dari 'Principle'?", "id": "Prinsip" },
    { "en": "Kata Baku Dari 'Print'?", "id": "Cetak" },
    { "en": "Kata Baku Dari 'Printer'?", "id": "Pencetak" },
    { "en": "Kata Baku Dari 'Prior'?", "id": "Sebelum" },
    { "en": "Kata Baku Dari 'Prisoner'?", "id": "Tahanan" },
    { "en": "Kata Baku Dari 'Privilege'?", "id": "Hak Istimewa" },
    { "en": "Kata Baku Dari 'Prize'?", "id": "Hadiah" },
    { "en": "Kata Baku Dari 'Pro'?", "id": "Pro" },
    { "en": "Kata Baku Dari 'Probability'?", "id": "Probabilitas" },
    { "en": "Kata Baku Dari 'Process'?", "id": "Proses" },
    { "en": "Kata Baku Dari 'Procession'?", "id": "Prosesi" },
    { "en": "Kata Baku Dari 'Produce'?", "id": "Menghasilkan" },
    { "en": "Kata Baku Dari 'Producer'?", "id": "Produser" },
    { "en": "Kata Baku Dari 'Product'?", "id": "Produk" },
    { "en": "Kata Baku Dari 'Production'?", "id": "Produksi" },
    { "en": "Kata Baku Dari 'Profession'?", "id": "Profesi" },
    { "en": "Kata Baku Dari 'Profound'?", "id": "Mendalam" },
    { "en": "Kata Baku Dari 'Progress'?", "id": "Kemajuan" },
    { "en": "Kata Baku Dari 'Prohibition'?", "id": "Larangan" },
    { "en": "Kata Baku Dari 'Projection'?", "id": "Proyeksi" },
    { "en": "Kata Baku Dari 'Proletariat'?", "id": "Proletariat" },
    { "en": "Kata Baku Dari 'Promise'?", "id": "Janji" },
    { "en": "Kata Baku Dari 'Promotion'?", "id": "Promosi" },
    { "en": "Kata Baku Dari 'Prompt'?", "id": "Prompt" },
    { "en": "Kata Baku Dari 'Pronoun'?", "id": "Pronomina" },
    { "en": "Kata Baku Dari 'Pronunciation'?", "id": "Pengucapan" },
    { "en": "Kata Baku Dari 'Proof'?", "id": "Bukti" },
    { "en": "Kata Baku Dari 'Propaganda'?", "id": "Propaganda" },
    { "en": "Kata Baku Dari 'Property'?", "id": "Properti" },
    { "en": "Kata Baku Dari 'Prophecy'?", "id": "Nubuatan" },
    { "en": "Kata Baku Dari 'Prophet'?", "id": "Nabi" },
    { "en": "Kata Baku Dari 'Proportion'?", "id": "Proporsi" },
    { "en": "Kata Baku Dari 'Proposal'?", "id": "Proposal" },
    { "en": "Kata Baku Dari 'Prose'?", "id": "Prosa" },
    { "en": "Kata Baku Dari 'Prosecution'?", "id": "Penuntutan" },
    { "en": "Kata Baku Dari 'Prospect'?", "id": "Prospek" },
    { "en": "Kata Baku Dari 'Prostitution'?", "id": "Prostitusi" },
    { "en": "Kata Baku Dari 'Protection'?", "id": "Perlindungan" },
    { "en": "Kata Baku Dari 'Protein'?", "id": "Protein" },
    { "en": "Kata Baku Dari 'Protest'?", "id": "Protes" },
    { "en": "Kata Baku Dari 'Proud'?", "id": "Bangga" },
    { "en": "Kata Baku Dari 'Proverb'?", "id": "Peribahasa" },
    { "en": "Kata Baku Dari 'Provide'?", "id": "Menyediakan" },
    { "en": "Kata Baku Dari 'Province'?", "id": "Provinsi" },
    { "en": "Kata Baku Dari 'Provision'?", "id": "Ketentuan" },
    { "en": "Kata Baku Dari 'Provocation'?", "id": "Provokasi" },
    { "en": "Kata Baku Dari 'Psychiatrist'?", "id": "Psikiater" },
    { "en": "Kata Baku Dari 'Psychic'?", "id": "Paranormal" },
    { "en": "Kata Baku Dari 'Psychology'?", "id": "Psikologi" },
    { "en": "Kata Baku Dari 'Puberty'?", "id": "Pubertas" },
    { "en": "Kata Baku Dari 'Publication'?", "id": "Publikasi" },
    { "en": "Kata Baku Dari 'Publicity'?", "id": "Publisitas" },
    { "en": "Kata Baku Dari 'Publish'?", "id": "Terbitkan" },
    { "en": "Kata Baku Dari 'Pudding'?", "id": "Puding" },
    { "en": "Kata Baku Dari 'Puddle'?", "id": "Genangan" },
    { "en": "Kata Baku Dari 'Puff'?", "id": "Kepulan" },
    { "en": "Kata Baku Dari 'Pull'?", "id": "Tarik" },
    { "en": "Kata Baku Dari 'Pulp'?", "id": "Bubur" },
    { "en": "Kata Baku Dari 'Pulse'?", "id": "Denyut" },
    { "en": "Kata Baku Dari 'Pump'?", "id": "Pompa" },
    { "en": "Kata Baku Dari 'Pumpkin'?", "id": "Labu" },
    { "en": "Kata Baku Dari 'Punch'?", "id": "Pukulan" },
    { "en": "Kata Baku Dari 'Punctuation'?", "id": "Tanda Baca" },
    { "en": "Kata Baku Dari 'Puncture'?", "id": "Tusukan" },
    { "en": "Kata Baku Dari 'Punishment'?", "id": "Hukuman" },
    { "en": "Kata Baku Dari 'Pupil'?", "id": "Murid" },
    { "en": "Kata Baku Dari 'Puppet'?", "id": "Boneka" },
    { "en": "Kata Baku Dari 'Puppy'?", "id": "Anak Anjing" },
    { "en": "Kata Baku Dari 'Purchase'?", "id": "Pembelian" },
    { "en": "Kata Baku Dari 'Pure'?", "id": "Murni" },
    { "en": "Kata Baku Dari 'Purple'?", "id": "Ungu" },
    { "en": "Kata Baku Dari 'Purpose'?", "id": "Tujuan" },
    { "en": "Kata Baku Dari 'Purse'?", "id": "Dompet" },
    { "en": "Kata Baku Dari 'Pursuit'?", "id": "Pengejaran" },
    { "en": "Kata Baku Dari 'Push'?", "id": "Dorong" },
    { "en": "Kata Baku Dari 'Put'?", "id": "Letakkan" },
    { "en": "Kata Baku Dari 'Pyramid'?", "id": "Piramida" },
    { "en": "Kata Baku Dari 'Quack'?", "id": "Dukun" },
    { "en": "Kata Baku Dari 'Quadrangle'?", "id": "Segi Empat" },
    { "en": "Kata Baku Dari 'Quail'?", "id": "Puyuh" },
    { "en": "Kata Baku Dari 'Qualification'?", "id": "Kualifikasi" },
    { "en": "Kata Baku Dari 'Quality'?", "id": "Kualitas" },
    { "en": "Kata Baku Dari 'Quantity'?", "id": "Kuantitas" },
    { "en": "Kata Baku Dari 'Quarantine'?", "id": "Karantina" },
    { "en": "Kata Baku Dari 'Quarrel'?", "id": "Pertengkaran" },
    { "en": "Kata Baku Dari 'Quarry'?", "id": "Tambang" },
    { "en": "Kata Baku Dari 'Quarter'?", "id": "Seperempat" },
    { "en": "Kata Baku Dari 'Quartet'?", "id": "Kuartet" },
    { "en": "Kata Baku Dari 'Quartz'?", "id": "Kuarsa" },
    { "en": "Kata Baku Dari 'Queen'?", "id": "Ratu" },
    { "en": "Kata Baku Dari 'Quest'?", "id": "Pencarian" },
    { "en": "Kata Baku Dari 'Question'?", "id": "Pertanyaan" },
    { "en": "Kata Baku Dari 'Questionnaire'?", "id": "Kuesioner" },
    { "en": "Kata Baku Dari 'Queue'?", "id": "Antrean" },
    { "en": "Kata Baku Dari 'Quick'?", "id": "Cepat" },
    { "en": "Kata Baku Dari 'Quiet'?", "id": "Tenang" },
    { "en": "Kata Baku Dari 'Quilt'?", "id": "Selimut" },
    { "en": "Kata Baku Dari 'Quit'?", "id": "Berhenti" },
    { "en": "Kata Baku Dari 'Quiz'?", "id": "Kuis" },
    { "en": "Kata Baku Dari 'Quotation'?", "id": "Kutipan" },
    { "en": "Kata Baku Dari 'Quote'?", "id": "Kutip" },
    { "en": "Kata Baku Dari 'Rabbit'?", "id": "Kelinci" },
    { "en": "Kata Baku Dari 'Rabies'?", "id": "Rabies" },
    { "en": "Kata Baku Dari 'Race'?", "id": "Perlombaan" },
    { "en": "Kata Baku Dari 'Rack'?", "id": "Rak" },
    { "en": "Kata Baku Dari 'Racket'?", "id": "Raket" },
    { "en": "Kata Baku Dari 'Radar'?", "id": "Radar" },
    { "en": "Kata Baku Dari 'Radiation'?", "id": "Radiasi" },
    { "en": "Kata Baku Dari 'Radiator'?", "id": "Radiator" },
    { "en": "Kata Baku Dari 'Radical'?", "id": "Radikal" },
    { "en": "Kata Baku Dari 'Radio'?", "id": "Radio" },
    { "en": "Kata Baku Dari 'Radish'?", "id": "Lobak" },
    { "en": "Kata Baku Dari 'Radium'?", "id": "Radium" },
    { "en": "Kata Baku Dari 'Radius'?", "id": "Radius" },
    { "en": "Kata Baku Dari 'Raft'?", "id": "Rakit" },
    { "en": "Kata Baku Dari 'Rage'?", "id": "Kemarahan" },
    { "en": "Kata Baku Dari 'Raid'?", "id": "Penggerebekan" },
    { "en": "Kata Baku Dari 'Rail'?", "id": "Rel" },
    { "en": "Kata Baku Dari 'Railway'?", "id": "Jalur Kereta Api" },
    { "en": "Kata Baku Dari 'Rain'?", "id": "Hujan" },
    { "en": "Kata Baku Dari 'Rainbow'?", "id": "Pelangi" },
    { "en": "Kata Baku Dari 'Raincoat'?", "id": "Jas Hujan" },
    { "en": "Kata Baku Dari 'Raise'?", "id": "Menaikkan" },
    { "en": "Kata Baku Dari 'Raisin'?", "id": "Kismis" },
    { "en": "Kata Baku Dari 'Rally'?", "id": "Reli" },
    { "en": "Kata Baku Dari 'Ram'?", "id": "Domba Jantan" },
    { "en": "Kata Baku Dari 'Ramp'?", "id": "Jalan Landai" },
    { "en": "Kata Baku Dari 'Ranch'?", "id": "Peternakan" },
    { "en": "Kata Baku Dari 'Random'?", "id": "Acak" },
    { "en": "Kata Baku Dari 'Range'?", "id": "Jangkauan" },
    { "en": "Kata Baku Dari 'Ranger'?", "id": "Penjaga" },
    { "en": "Kata Baku Dari 'Rank'?", "id": "Pangkat" },
    { "en": "Kata Baku Dari 'Ransom'?", "id": "Tebusan" },
    { "en": "Kata Baku Dari 'Rap'?", "id": "Rap" },
    { "en": "Kata Baku Dari 'Rape'?", "id": "Pemerkosaan" },
    { "en": "Kata Baku Dari 'Rapid'?", "id": "Cepat" },
    { "en": "Kata Baku Dari 'Rare'?", "id": "Langka" },
    { "en": "Kata Baku Dari 'Rascal'?", "id": "Bajingan" },
    { "en": "Kata Baku Dari 'Rash'?", "id": "Ruam" },
    { "en": "Kata Baku Dari 'Raspberry'?", "id": "Rasberi" },
    { "en": "Kata Baku Dari 'Rat'?", "id": "Tikus" },
    { "en": "Kata Baku Dari 'Rate'?", "id": "Tarif" },
    { "en": "Kata Baku Dari 'Ratio'?", "id": "Rasio" },
    { "en": "Kata Baku Dari 'Ration'?", "id": "Ransum" },
    { "en": "Kata Baku Dari 'Rational'?", "id": "Rasional" },
    { "en": "Kata Baku Dari 'Rattle'?", "id": "Derak" },
    { "en": "Kata Baku Dari 'Ravage'?", "id": "Kerusakan" },
    { "en": "Kata Baku Dari 'Raw'?", "id": "Mentah" },
    { "en": "Kata Baku Dari 'Ray'?", "id": "Sinar" },
    { "en": "Kata Baku Dari 'Razor'?", "id": "Pisau Cukur" },
    { "en": "Kata Baku Dari 'Reach'?", "id": "Jangkau" },
    { "en": "Kata Baku Dari 'Reaction'?", "id": "Reaksi" },
    { "en": "Kata Baku Dari 'Read'?", "id": "Baca" },
    { "en": "Kata Baku Dari 'Reader'?", "id": "Pembaca" },
    { "en": "Kata Baku Dari 'Ready'?", "id": "Siap" },
    { "en": "Kata Baku Dari 'Real'?", "id": "Nyata" },
    { "en": "Kata Baku Dari 'Realistic'?", "id": "Realistis" },
    { "en": "Kata Baku Dari 'Reality'?", "id": "Realitas" },
    { "en": "Kata Baku Dari 'Realm'?", "id": "Ranah" },
    { "en": "Kata Baku Dari 'Rear'?", "id": "Belakang" },
    { "en": "Kata Baku Dari 'Reason'?", "id": "Alasan" },
    { "en": "Kata Baku Dari 'Rebel'?", "id": "Pemberontak" },
    { "en": "Kata Baku Dari 'Rebellion'?", "id": "Pemberontakan" },
    { "en": "Kata Baku Dari 'Rebound'?", "id": "Pantulan" },
    { "en": "Kata Baku Dari 'Rebuild'?", "id": "Membangun Kembali" },
    { "en": "Kata Baku Dari 'Recall'?", "id": "Mengingat Kembali" },
    { "en": "Kata Baku Dari 'Receipt'?", "id": "Kuitansi" },
    { "en": "Kata Baku Dari 'Receive'?", "id": "Menerima" },
    { "en": "Kata Baku Dari 'Receiver'?", "id": "Penerima" },
    { "en": "Kata Baku Dari 'Recent'?", "id": "Baru-baru Ini" },
    { "en": "Kata Baku Dari 'Reception'?", "id": "Resepsi" },
    { "en": "Kata Baku Dari 'Recession'?", "id": "Resesi" },
    { "en": "Kata Baku Dari 'Recipe'?", "id": "Resep" },
    { "en": "Kata Baku Dari 'Recipient'?", "id": "Penerima" },
    { "en": "Kata Baku Dari 'Recital'?", "id": "Resital" },
    { "en": "Kata Baku Dari 'Reckless'?", "id": "Ceroboh" },
    { "en": "Kata Baku Dari 'Recognition'?", "id": "Pengakuan" },
    { "en": "Kata Baku Dari 'Recommendation'?", "id": "Rekomendasi" },
    { "en": "Kata Baku Dari 'Reconstruction'?", "id": "Rekonstruksi" },
    { "en": "Kata Baku Dari 'Record'?", "id": "Rekaman" },
    { "en": "Kata Baku Dari 'Recorder'?", "id": "Perekam" },
    { "en": "Kata Baku Dari 'Recovery'?", "id": "Pemulihan" },
    { "en": "Kata Baku Dari 'Recruit'?", "id": "Rekrut" },
    { "en": "Kata Baku Dari 'Rectangle'?", "id": "Persegi Panjang" },
    { "en": "Kata Baku Dari 'Recycle'?", "id": "Daur Ulang" },
    { "en": "Kata Baku Dari 'Red'?", "id": "Merah" },
    { "en": "Kata Baku Dari 'Redeem'?", "id": "Menebus" },
    { "en": "Kata Baku Dari 'Reduce'?", "id": "Mengurangi" },
    { "en": "Kata Baku Dari 'Reduction'?", "id": "Pengurangan" },
    { "en": "Kata Baku Dari 'Reef'?", "id": "Terumbu" },
    { "en": "Kata Baku Dari 'Reel'?", "id": "Gulungan" },
    { "en": "Kata Baku Dari 'Referee'?", "id": "Wasit" },
    { "en": "Kata Baku Dari 'Refinery'?", "id": "Kilang" },
    { "en": "Kata Baku Dari 'Reflection'?", "id": "Refleksi" },
    { "en": "Kata Baku Dari 'Reform'?", "id": "Reformasi" },
    { "en": "Kata Baku Dari 'Refuge'?", "id": "Perlindungan" },
    { "en": "Kata Baku Dari 'Refugee'?", "id": "Pengungsi" },
    { "en": "Kata Baku Dari 'Refund'?", "id": "Pengembalian Dana" },
    { "en": "Kata Baku Dari 'Refusal'?", "id": "Penolakan" },
    { "en": "Kata Baku Dari 'Regard'?", "id": "Anggapan" },
    { "en": "Kata Baku Dari 'Regency'?", "id": "Kabupaten" },
    { "en": "Kata Baku Dari 'Regent'?", "id": "Bupati" },
    { "en": "Kata Baku Dari 'Regime'?", "id": "Rezim" },
    { "en": "Kata Baku Dari 'Regiment'?", "id": "Resimen" },
    { "en": "Kata Baku Dari 'Region'?", "id": "Wilayah" },
    { "en": "Kata Baku Dari 'Register'?", "id": "Daftar" },
    { "en": "Kata Baku Dari 'Registration'?", "id": "Registrasi" },
    { "en": "Kata Baku Dari 'Regret'?", "id": "Penyesalan" },
    { "en": "Kata Baku Dari 'Regulation'?", "id": "Regulasi" },
    { "en": "Kata Baku Dari 'Rehearsal'?", "id": "Gladi" },
    { "en": "Kata Baku Dari 'Reign'?", "id": "Pemerintahan" },
    { "en": "Kata Baku Dari 'Rein'?", "id": "Tali Kekang" },
    { "en": "Kata Baku Dari 'Reinforcement'?", "id": "Penguatan" },
    { "en": "Kata Baku Dari 'Reject'?", "id": "Tolak" },
    { "en": "Kata Baku Dari 'Rejection'?", "id": "Penolakan" },
    { "en": "Kata Baku Dari 'Relation'?", "id": "Relasi" },
    { "en": "Kata Baku Dari 'Relationship'?", "id": "Hubungan" },
    { "en": "Kata Baku Dari 'Relative'?", "id": "Relatif" },
    { "en": "Kata Baku Dari 'Relax'?", "id": "Santai" },
    { "en": "Kata Baku Dari 'Relaxation'?", "id": "Relaksasi" },
    { "en": "Kata Baku Dari 'Relevant'?", "id": "Relevan" },
    { "en": "Kata Baku Dari 'Reliable'?", "id": "Dapat Diandalkan" },
    { "en": "Kata Baku Dari 'Relic'?", "id": "Relik" },
    { "en": "Kata Baku Dari 'Relief'?", "id": "Lega" },
    { "en": "Kata Baku Dari 'Religion'?", "id": "Agama" },
    { "en": "Kata Baku Dari 'Reluctant'?", "id": "Enggan" },
    { "en": "Kata Baku Dari 'Remain'?", "id": "Tinggal" },
    { "en": "Kata Baku Dari 'Remainder'?", "id": "Sisa" },
    { "en": "Kata Baku Dari 'Remains'?", "id": "Sisa-sisa" },
    { "en": "Kata Baku Dari 'Remark'?", "id": "Komentar" },
    { "en": "Kata Baku Dari 'Remedy'?", "id": "Obat" },
    { "en": "Kata Baku Dari 'Remember'?", "id": "Ingat" },
    { "en": "Kata Baku Dari 'Remind'?", "id": "Ingatkan" },
    { "en": "Kata Baku Dari 'Reminder'?", "id": "Pengingat" },
    { "en": "Kata Baku Dari 'Remote'?", "id": "Jarak Jauh" },
    { "en": "Kata Baku Dari 'Removal'?", "id": "Penghapusan" },
    { "en": "Kata Baku Dari 'Remove'?", "id": "Hapus" },
    { "en": "Kata Baku Dari 'Render'?", "id": "Render" },
    { "en": "Kata Baku Dari 'Rendezvous'?", "id": "Pertemuan" },
    { "en": "Kata Baku Dari 'Renew'?", "id": "Perbarui" },
    { "en": "Kata Baku Dari 'Rent'?", "id": "Sewa" },
    { "en": "Kata Baku Dari 'Repair'?", "id": "Perbaikan" },
    { "en": "Kata Baku Dari 'Repay'?", "id": "Membayar Kembali" },
    { "en": "Kata Baku Dari 'Repeat'?", "id": "Ulangi" },
    { "en": "Kata Baku Dari 'Repel'?", "id": "Mengusir" },
    { "en": "Kata Baku Dari 'Repent'?", "id": "Bertobat" },
    { "en": "Kata Baku Dari 'Repetition'?", "id": "Pengulangan" },
    { "en": "Kata Baku Dari 'Replace'?", "id": "Ganti" },
    { "en": "Kata Baku Dari 'Replacement'?", "id": "Pengganti" },
    { "en": "Kata Baku Dari 'Reply'?", "id": "Balasan" },
    { "en": "Kata Baku Dari 'Report'?", "id": "Laporan" },
    { "en": "Kata Baku Dari 'Reporter'?", "id": "Reporter" },
    { "en": "Kata Baku Dari 'Replay'?", "id": "Siaran Ulang" },
    { "en": "Kata Baku Dari 'Representation'?", "id": "Representasi" },
    { "en": "Kata Baku Dari 'Representative'?", "id": "Perwakilan" },
    { "en": "Kata Baku Dari 'Reproduction'?", "id": "Reproduksi" },
    { "en": "Kata Baku Dari 'Reputation'?", "id": "Reputasi" },
    { "en": "Kata Baku Dari 'Request'?", "id": "Permintaan" },
    { "en": "Kata Baku Dari 'Requirement'?", "id": "Persyaratan" },
    { "en": "Kata Baku Dari 'Rescue'?", "id": "Penyelamatan" },
    { "en": "Kata Baku Dari 'Research'?", "id": "Riset" },
    { "en": "Kata Baku Dari 'Resemblance'?", "id": "Kemiripan" },
    { "en": "Kata Baku Dari 'Reservation'?", "id": "Reservasi" },
    { "en": "Kata Baku Dari 'Reserve'?", "id": "Cadangan" },
    { "en": "Kata Baku Dari 'Reservoir'?", "id": "Waduk" },
    { "en": "Kata Baku Dari 'Residence'?", "id": "Kediaman" },
    { "en": "Kata Baku Dari 'Resident'?", "id": "Penduduk" },
    { "en": "Kata Baku Dari 'Residue'?", "id": "Residu" },
    { "en": "Kata Baku Dari 'Resignation'?", "id": "Pengunduran Diri" },
    { "en": "Kata Baku Dari 'Resilience'?", "id": "Ketahanan" },
    { "en": "Kata Baku Dari 'Resistance'?", "id": "Perlawanan" },
    { "en": "Kata Baku Dari 'Resolution'?", "id": "Resolusi" },
    { "en": "Kata Baku Dari 'Resort'?", "id": "Resor" },
    { "en": "Kata Baku Dari 'Resource'?", "id": "Sumber Daya" },
    { "en": "Kata Baku Dari 'Respect'?", "id": "Rasa Hormat" },
    { "en": "Kata Baku Dari 'Responsibility'?", "id": "Tanggung Jawab" },
    { "en": "Kata Baku Dari 'Rest'?", "id": "Istirahat" },
    { "en": "Kata Baku Dari 'Restoration'?", "id": "Restorasi" },
    { "en": "Kata Baku Dari 'Restriction'?", "id": "Pembatasan" },
    { "en": "Kata Baku Dari 'Result'?", "id": "Hasil" },
    { "en": "Kata Baku Dari 'Resume'?", "id": "Resume" },
    { "en": "Kata Baku Dari 'Retaliation'?", "id": "Pembalasan" },
    { "en": "Kata Baku Dari 'Retirement'?", "id": "Pensiun" },
    { "en": "Kata Baku Dari 'Retreat'?", "id": "Mundur" },
    { "en": "Kata Baku Dari 'Return'?", "id": "Kembali" },
    { "en": "Kata Baku Dari 'Reunion'?", "id": "Reuni" },
    { "en": "Kata Baku Dari 'Reveal'?", "id": "Mengungkap" },
    { "en": "Kata Baku Dari 'Revenge'?", "id": "Pembalasan Dendam" },
    { "en": "Kata Baku Dari 'Revenue'?", "id": "Pendapatan" },
    { "en": "Kata Baku Dari 'Reverse'?", "id": "Membalik" },
    { "en": "Kata Baku Dari 'Review'?", "id": "Ulasan" },
    { "en": "Kata Baku Dari 'Revision'?", "id": "Revisi" },
    { "en": "Kata Baku Dari 'Revival'?", "id": "Kebangkitan" },
    { "en": "Kata Baku Dari 'Reward'?", "id": "Hadiah" },
    { "en": "Kata Baku Dari 'Rhetoric'?", "id": "Retorika" },
    { "en": "Kata Baku Dari 'Rhyme'?", "id": "Rima" },
    { "en": "Kata Baku Dari 'Rhythm'?", "id": "Ritme" },
    { "en": "Kata Baku Dari 'Rib'?", "id": "Tulang Rusuk" },
    { "en": "Kata Baku Dari 'Rice'?", "id": "Beras" },
    { "en": "Kata Baku Dari 'Rich'?", "id": "Kaya" },
    { "en": "Kata Baku Dari 'Ride'?", "id": "Tumpangan" },
    { "en": "Kata Baku Dari 'Ridge'?", "id": "Punggung Bukit" },
    { "en": "Kata Baku Dari 'Ridicule'?", "id": "Ejekan" },
    { "en": "Kata Baku Dari 'Rifle'?", "id": "Senapan" },
    { "en": "Kata Baku Dari 'Right'?", "id": "Benar" },
    { "en": "Kata Baku Dari 'Rigid'?", "id": "Kaku" },
    { "en": "Kata Baku Dari 'Rim'?", "id": "Pelek" },
    { "en": "Kata Baku Dari 'Ring'?", "id": "Cincin" },
    { "en": "Kata Baku Dari 'Riot'?", "id": "Kerusuhan" },
    { "en": "Kata Baku Dari 'Rip'?", "id": "Robekan" },
    { "en": "Kata Baku Dari 'Ripe'?", "id": "Matang" },
    { "en": "Kata Baku Dari 'Ripple'?", "id": "Riak" },
    { "en": "Kata Baku Dari 'Rise'?", "id": "Kenaikan" },
    { "en": "Kata Baku Dari 'Rite'?", "id": "Ritus" },
    { "en": "Kata Baku Dari 'River'?", "id": "Sungai" },
    { "en": "Kata Baku Dari 'Road'?", "id": "Jalan" },
    { "en": "Kata Baku Dari 'Roar'?", "id": "Auman" },
    { "en": "Kata Baku Dari 'Roast'?", "id": "Panggang" },
    { "en": "Kata Baku Dari 'Robber'?", "id": "Perampok" },
    { "en": "Kata Baku Dari 'Robe'?", "id": "Jubah" },
    { "en": "Kata Baku Dari 'Robust'?", "id": "Kuat" },
    { "en": "Kata Baku Dari 'Rock'?", "id": "Batu" },
    { "en": "Kata Baku Dari 'Rocket'?", "id": "Roket" },
    { "en": "Kata Baku Dari 'Rod'?", "id": "Batang" },
    { "en": "Kata Baku Dari 'Role'?", "id": "Peran" },
    { "en": "Kata Baku Dari 'Roll'?", "id": "Gulungan" },
    { "en": "Kata Baku Dari 'Roof'?", "id": "Atap" },
    { "en": "Kata Baku Dari 'Rook'?", "id": "Benteng" },
    { "en": "Kata Baku Dari 'Room'?", "id": "Ruangan" },
    { "en": "Kata Baku Dari 'Rooster'?", "id": "Ayam Jantan" },
    { "en": "Kata Baku Dari 'Root'?", "id": "Akar" },
    { "en": "Kata Baku Dari 'Rope'?", "id": "Tali" },
    { "en": "Kata Baku Dari 'Rot'?", "id": "Busuk" },
    { "en": "Kata Baku Dari 'Rough'?", "id": "Kasar" },
    { "en": "Kata Baku Dari 'Round'?", "id": "Ronde" },
    { "en": "Kata Baku Dari 'Route'?", "id": "Rute" },
    { "en": "Kata Baku Dari 'Routine'?", "id": "Rutin" },
    { "en": "Kata Baku Dari 'Row'?", "id": "Baris" },
    { "en": "Kata Baku Dari 'Royal'?", "id": "Kerajaan" },
    { "en": "Kata Baku Dari 'Rubber'?", "id": "Karet" },
    { "en": "Kata Baku Dari 'Rubbish'?", "id": "Sampah" },
    { "en": "Kata Baku Dari 'Ruby'?", "id": "Rubi" },
    { "en": "Kata Baku Dari 'Rude'?", "id": "Kasar" },
    { "en": "Kata Baku Dari 'Rug'?", "id": "Karpet" },
    { "en": "Kata Baku Dari 'Ruin'?", "id": "Reruntuhan" },
    { "en": "Kata Baku Dari 'Rule'?", "id": "Aturan" },
    { "en": "Kata Baku Dari 'Ruler'?", "id": "Penggaris" },
    { "en": "Kata Baku Dari 'Rumor'?", "id": "Rumor" },
    { "en": "Kata Baku Dari 'Run'?", "id": "Lari" },
    { "en": "Kata Baku Dari 'Rural'?", "id": "Pedesaan" },
    { "en": "Kata Baku Dari 'Rush'?", "id": "Terburu-buru" },
    { "en": "Kata Baku Dari 'Rust'?", "id": "Karat" },
    { "en": "Kata Baku Dari 'Sack'?", "id": "Karung" },
    { "en": "Kata Baku Dari 'Sacred'?", "id": "Suci" },
    { "en": "Kata Baku Dari 'Sacrifice'?", "id": "Pengorbanan" },
    { "en": "Kata Baku Dari 'Sad'?", "id": "Sedih" },
    { "en": "Kata Baku Dari 'Sadness'?", "id": "Kesedihan" },
    { "en": "Kata Baku Dari 'Safe'?", "id": "Aman" },
    { "en": "Kata Baku Dari 'Safety'?", "id": "Keamanan" },
    { "en": "Kata Baku Dari 'Saffron'?", "id": "Safron" },
    { "en": "Kata Baku Dari 'Sail'?", "id": "Layar" },
    { "en": "Kata Baku Dari 'Sailor'?", "id": "Pelaut" },
    { "en": "Kata Baku Dari 'Saint'?", "id": "Santo" },
    { "en": "Kata Baku Dari 'Sake'?", "id": "Sake" },
    { "en": "Kata Baku Dari 'Salary'?", "id": "Gaji" },
    { "en": "Kata Baku Dari 'Sale'?", "id": "Obral" },
    { "en": "Kata Baku Dari 'Saliva'?", "id": "Air Liur" },
    { "en": "Kata Baku Dari 'Salt'?", "id": "Garam" },
    { "en": "Kata Baku Dari 'Salute'?", "id": "Salut" },
    { "en": "Kata Baku Dari 'Salvation'?", "id": "Keselamatan" },
    { "en": "Kata Baku Dari 'Sanction'?", "id": "Sanksi" },
    { "en": "Kata Baku Dari 'Sanctuary'?", "id": "Suaka" },
    { "en": "Kata Baku Dari 'Sand'?", "id": "Pasir" },
    { "en": "Kata Baku Dari 'Sandal'?", "id": "Sandal" },
    { "en": "Kata Baku Dari 'Sandwich'?", "id": "Roti Lapis" },
    { "en": "Kata Baku Dari 'Sane'?", "id": "Waras" },
    { "en": "Kata Baku Dari 'Sapphire'?", "id": "Safir" },
    { "en": "Kata Baku Dari 'Sarcasm'?", "id": "Sarkasme" },
    { "en": "Kata Baku Dari 'Sardine'?", "id": "Sarden" },
    { "en": "Kata Baku Dari 'Satisfaction'?", "id": "Kepuasan" },
    { "en": "Kata Baku Dari 'Saucer'?", "id": "Tatakan" },
    { "en": "Kata Baku Dari 'Sausage'?", "id": "Sosis" },
    { "en": "Kata Baku Dari 'Savage'?", "id": "Ganas" },
    { "en": "Kata Baku Dari 'Saw'?", "id": "Gergaji" },
    { "en": "Kata Baku Dari 'Say'?", "id": "Katakan" },
    { "en": "Kata Baku Dari 'Scab'?", "id": "Keropeng" },
    { "en": "Kata Baku Dari 'Scaffold'?", "id": "Perancah" },
    { "en": "Kata Baku Dari 'Scale'?", "id": "Timbangan" },
    { "en": "Kata Baku Dari 'Scallop'?", "id": "Kerang" },
    { "en": "Kata Baku Dari 'Scalp'?", "id": "Kulit Kepala" },
    { "en": "Kata Baku Dari 'Scandal'?", "id": "Skandal" },
    { "en": "Kata Baku Dari 'Scar'?", "id": "Bekas Luka" },
    { "en": "Kata Baku Dari 'Scare'?", "id": "Menakuti" },
    { "en": "Kata Baku Dari 'Scarf'?", "id": "Syal" },
    { "en": "Kata Baku Dari 'Scarlet'?", "id": "Merah Terang" },
    { "en": "Kata Baku Dari 'Scatter'?", "id": "Menyebar" },
    { "en": "Kata Baku Dari 'Scenario'?", "id": "Skenario" },
    { "en": "Kata Baku Dari 'Scene'?", "id": "Adegan" },
    { "en": "Kata Baku Dari 'Scent'?", "id": "Aroma" },
    { "en": "Kata Baku Dari 'Schedule'?", "id": "Jadwal" },
    { "en": "Kata Baku Dari 'Scheme'?", "id": "Skema" },
    { "en": "Kata Baku Dari 'Scholar'?", "id": "Sarjana" },
    { "en": "Kata Baku Dari 'School'?", "id": "Sekolah" },
    { "en": "Kata Baku Dari 'Scissors'?", "id": "Gunting" },
    { "en": "Kata Baku Dari 'Scoop'?", "id": "Sendok" },
    { "en": "Kata Baku Dari 'Scope'?", "id": "Cakupan" },
    { "en": "Kata Baku Dari 'Scorpion'?", "id": "Kalajengking" },
    { "en": "Kata Baku Dari 'Scout'?", "id": "Pramuka" },
    { "en": "Kata Baku Dari 'Scramble'?", "id": "Berebut" },
    { "en": "Kata Baku Dari 'Scrap'?", "id": "Potongan" },
    { "en": "Kata Baku Dari 'Scrape'?", "id": "Mengikis" },
    { "en": "Kata Baku Dari 'Scratch'?", "id": "Goresan" },
    { "en": "Kata Baku Dari 'Scream'?", "id": "Jeritan" },
    { "en": "Kata Baku Dari 'Screen'?", "id": "Layar" },
    { "en": "Kata Baku Dari 'Screw'?", "id": "Sekrup" },
    { "en": "Kata Baku Dari 'Scribble'?", "id": "Coretan" },
    { "en": "Kata Baku Dari 'Script'?", "id": "Naskah" },
    { "en": "Kata Baku Dari 'Scroll'?", "id": "Gulir" },
    { "en": "Kata Baku Dari 'Scrub'?", "id": "Menggosok" },
    { "en": "Kata Baku Dari 'Scuba'?", "id": "Skuba" },
    { "en": "Kata Baku Dari 'Sculptor'?", "id": "Pematung" },
    { "en": "Kata Baku Dari 'Sculpture'?", "id": "Patung" },
    { "en": "Kata Baku Dari 'Sea'?", "id": "Laut" },
    { "en": "Kata Baku Dari 'Seal'?", "id": "Segel" },
    { "en": "Kata Baku Dari 'Seam'?", "id": "Jahitan" },
    { "en": "Kata Baku Dari 'Search'?", "id": "Pencarian" },
    { "en": "Kata Baku Dari 'Seashore'?", "id": "Tepi Laut" },
    { "en": "Kata Baku Dari 'Seasick'?", "id": "Mabuk Laut" },
    { "en": "Kata Baku Dari 'Season'?", "id": "Musim" },
    { "en": "Kata Baku Dari 'Seat'?", "id": "Tempat Duduk" },
    { "en": "Kata Baku Dari 'Seaweed'?", "id": "Rumput Laut" },
    { "en": "Kata Baku Dari 'Second'?", "id": "Detik" },
    { "en": "Kata Baku Dari 'Secret'?", "id": "Rahasia" },
    { "en": "Kata Baku Dari 'Section'?", "id": "Seksi" },
    { "en": "Kata Baku Dari 'Sector'?", "id": "Sektor" },
    { "en": "Kata Baku Dari 'Secure'?", "id": "Aman" },
    { "en": "Kata Baku Dari 'Security'?", "id": "Keamanan" },
    { "en": "Kata Baku Dari 'See'?", "id": "Lihat" },
    { "en": "Kata Baku Dari 'Seed'?", "id": "Biji" },
    { "en": "Kata Baku Dari 'Seek'?", "id": "Mencari" },
    { "en": "Kata Baku Dari 'Segment'?", "id": "Segmen" },
    { "en": "Kata Baku Dari 'Seize'?", "id": "Merebut" },
    { "en": "Kata Baku Dari 'Seldom'?", "id": "Jarang" },
    { "en": "Kata Baku Dari 'Select'?", "id": "Pilih" },
    { "en": "Kata Baku Dari 'Selection'?", "id": "Seleksi" },
    { "en": "Kata Baku Dari 'Self'?", "id": "Diri" },
    { "en": "Kata Baku Dari 'Sell'?", "id": "Jual" },
    { "en": "Kata Baku Dari 'Semester'?", "id": "Semester" },
    { "en": "Kata Baku Dari 'Seminar'?", "id": "Seminar" },
    { "en": "Kata Baku Dari 'Senate'?", "id": "Senat" },
    { "en": "Kata Baku Dari 'Send'?", "id": "Kirim" },
    { "en": "Kata Baku Dari 'Senior'?", "id": "Senior" },
    { "en": "Kata Baku Dari 'Sensation'?", "id": "Sensasi" },
    { "en": "Kata Baku Dari 'Sense'?", "id": "Indra" },
    { "en": "Kata Baku Dari 'Sentence'?", "id": "Kalimat" },
    { "en": "Kata Baku Dari 'Sentiment'?", "id": "Sentimen" },
    { "en": "Kata Baku Dari 'Separate'?", "id": "Terpisah" },
    { "en": "Kata Baku Dari 'September'?", "id": "September" },
    { "en": "Kata Baku Dari 'Sequence'?", "id": "Urutan" },
    { "en": "Kata Baku Dari 'Series'?", "id": "Seri" },
    { "en": "Kata Baku Dari 'Serious'?", "id": "Serius" },
    { "en": "Kata Baku Dari 'Sermon'?", "id": "Khotbah" },
    { "en": "Kata Baku Dari 'Serpent'?", "id": "Ular" },
    { "en": "Kata Baku Dari 'Servant'?", "id": "Pelayan" },
    { "en": "Kata Baku Dari 'Serve'?", "id": "Saji" },
    { "en": "Kata Baku Dari 'Service'?", "id": "Layanan" },
    { "en": "Kata Baku Dari 'Session'?", "id": "Sesi" },
    { "en": "Kata Baku Dari 'Set'?", "id": "Set" },
    { "en": "Kata Baku Dari 'Settle'?", "id": "Menetap" },
    { "en": "Kata Baku Dari 'Seven'?", "id": "Tujuh" },
    { "en": "Kata Baku Dari 'Several'?", "id": "Beberapa" },
    { "en": "Kata Baku Dari 'Severe'?", "id": "Parah" },
    { "en": "Kata Baku Dari 'Sew'?", "id": "Jahit" },
    { "en": "Kata Baku Dari 'Sewer'?", "id": "Saluran Pembuangan" },
    { "en": "Kata Baku Dari 'Sex'?", "id": "Jenis Kelamin" },
    { "en": "Kata Baku Dari 'Shabby'?", "id": "Lusuh" },
    { "en": "Kata Baku Dari 'Shack'?", "id": "Gubuk" },
    { "en": "Kata Baku Dari 'Shade'?", "id": "Bayangan" },
    { "en": "Kata Baku Dari 'Shadow'?", "id": "Bayangan" },
    { "en": "Kata Baku Dari 'Shaft'?", "id": "Poros" },
    { "en": "Kata Baku Dari 'Shake'?", "id": "Guncang" },
    { "en": "Kata Baku Dari 'Shallow'?", "id": "Dangkal" },
    { "en": "Kata Baku Dari 'Shame'?", "id": "Malu" },
    { "en": "Kata Baku Dari 'Shape'?", "id": "Bentuk" },
    { "en": "Kata Baku Dari 'Shark'?", "id": "Hiu" },
    { "en": "Kata Baku Dari 'Sharp'?", "id": "Tajam" },
    { "en": "Kata Baku Dari 'Shave'?", "id": "Cukur" },
    { "en": "Kata Baku Dari 'She'?", "id": "Dia" },
    { "en": "Kata Baku Dari 'Sheath'?", "id": "Sarung" },
    { "en": "Kata Baku Dari 'Shed'?", "id": "Gudang" },
    { "en": "Kata Baku Dari 'Sheep'?", "id": "Domba" },
    { "en": "Kata Baku Dari 'Sheet'?", "id": "Lembar" },
    { "en": "Kata Baku Dari 'Shelf'?", "id": "Rak" },
    { "en": "Kata Baku Dari 'Shell'?", "id": "Cangkang" },
    { "en": "Kata Baku Dari 'Shelter'?", "id": "Tempat Berlindung" },
    { "en": "Kata Baku Dari 'Shepherd'?", "id": "Gembala" },
    { "en": "Kata Baku Dari 'Sheriff'?", "id": "Polisi" },
    { "en": "Kata Baku Dari 'Shield'?", "id": "Perisai" },
    { "en": "Kata Baku Dari 'Shine'?", "id": "Sinar" },
    { "en": "Kata Baku Dari 'Ship'?", "id": "Kapal" },
    { "en": "Kata Baku Dari 'Shipwreck'?", "id": "Karam" },
    { "en": "Kata Baku Dari 'Shirt'?", "id": "Kemeja" },
    { "en": "Kata Baku Dari 'Shiver'?", "id": "Menggigil" },
    { "en": "Kata Baku Dari 'Shock'?", "id": "Syok" },
    { "en": "Kata Baku Dari 'Shoe'?", "id": "Sepatu" },
    { "en": "Kata Baku Dari 'Shoot'?", "id": "Tembak" },
    { "en": "Kata Baku Dari 'Shop'?", "id": "Toko" },
    { "en": "Kata Baku Dari 'Shore'?", "id": "Pantai" },
    { "en": "Kata Baku Dari 'Short'?", "id": "Pendek" },
    { "en": "Kata Baku Dari 'Shot'?", "id": "Tembakan" },
    { "en": "Kata Baku Dari 'Shoulder'?", "id": "Bahu" },
    { "en": "Kata Baku Dari 'Shout'?", "id": "Teriakan" },
    { "en": "Kata Baku Dari 'Shovel'?", "id": "Sekop" },
    { "en": "Kata Baku Dari 'Show'?", "id": "Pertunjukan" },
    { "en": "Kata Baku Dari 'Shower'?", "id": "Pancuran" },
    { "en": "Kata Baku Dari 'Shred'?", "id": "Sobekan" },
    { "en": "Kata Baku Dari 'Shrewd'?", "id": "Cerdik" },
    { "en": "Kata Baku Dari 'Shrimp'?", "id": "Udang" },
    { "en": "Kata Baku Dari 'Shrine'?", "id": "Kuil" },
    { "en": "Kata Baku Dari 'Shrink'?", "id": "Menyusut" },
    { "en": "Kata Baku Dari 'Shrub'?", "id": "Semak" },
    { "en": "Kata Baku Dari 'Shrug'?", "id": "Mengangkat Bahu" },
    { "en": "Kata Baku Dari 'Shuffle'?", "id": "Kocok" },
    { "en": "Kata Baku Dari 'Shut'?", "id": "Tutup" },
    { "en": "Kata Baku Dari 'Shy'?", "id": "Malu" },
    { "en": "Kata Baku Dari 'Sibling'?", "id": "Saudara Kandung" },
    { "en": "Kata Baku Dari 'Sick'?", "id": "Sakit" },
    { "en": "Kata Baku Dari 'Side'?", "id": "Sisi" },
    { "en": "Kata Baku Dari 'Sidewalk'?", "id": "Trotoar" },
    { "en": "Kata Baku Dari 'Sieve'?", "id": "Saringan" },
    { "en": "Kata Baku Dari 'Sigh'?", "id": "Keluhan" },
    { "en": "Kata Baku Dari 'Sight'?", "id": "Penglihatan" },
    { "en": "Kata Baku Dari 'Sign'?", "id": "Tanda" },
    { "en": "Kata Baku Dari 'Signal'?", "id": "Sinyal" },
    { "en": "Kata Baku Dari 'Signature'?", "id": "Tanda Tangan" },
    { "en": "Kata Baku Dari 'Significance'?", "id": "Signifikansi" },
    { "en": "Kata Baku Dari 'Silent'?", "id": "Hening" },
    { "en": "Kata Baku Dari 'Silk'?", "id": "Sutra" },
    { "en": "Kata Baku Dari 'Silly'?", "id": "Konyol" },
    { "en": "Kata Baku Dari 'Silver'?", "id": "Perak" },
    { "en": "Kata Baku Dari 'Similar'?", "id": "Serupa" },
    { "en": "Kata Baku Dari 'Simple'?", "id": "Sederhana" },
    { "en": "Kata Baku Dari 'Sin'?", "id": "Dosa" },
    { "en": "Kata Baku Dari 'Since'?", "id": "Sejak" },
    { "en": "Kata Baku Dari 'Sincere'?", "id": "Tulus" },
    { "en": "Kata Baku Dari 'Sing'?", "id": "Menyanyi" },
    { "en": "Kata Baku Dari 'Singer'?", "id": "Penyanyi" },
    { "en": "Kata Baku Dari 'Single'?", "id": "Lajang" },
    { "en": "Kata Baku Dari 'Sink'?", "id": "Tenggelam" },
    { "en": "Kata Baku Dari 'Sinner'?", "id": "Pendosa" },
    { "en": "Kata Baku Dari 'Sip'?", "id": "Sesapan" },
    { "en": "Kata Baku Dari 'Sir'?", "id": "Tuan" },
    { "en": "Kata Baku Dari 'Siren'?", "id": "Sirene" },
    { "en": "Kata Baku Dari 'Sister'?", "id": "Saudari" },
    { "en": "Kata Baku Dari 'Sit'?", "id": "Duduk" },
    { "en": "Kata Baku Dari 'Site'?", "id": "Situs" },
    { "en": "Kata Baku Dari 'Situation'?", "id": "Situasi" },
    { "en": "Kata Baku Dari 'Six'?", "id": "Enam" },
    { "en": "Kata Baku Dari 'Size'?", "id": "Ukuran" },
    { "en": "Kata Baku Dari 'Skate'?", "id": "Seluncur" },
    { "en": "Kata Baku Dari 'Skeleton'?", "id": "Kerangka" },
    { "en": "Kata Baku Dari 'Sketch'?", "id": "Sketsa" },
    { "en": "Kata Baku Dari 'Skill'?", "id": "Keterampilan" },
    { "en": "Kata Baku Dari 'Skin'?", "id": "Kulit" },
    { "en": "Kata Baku Dari 'Skip'?", "id": "Lompat" },
    { "en": "Kata Baku Dari 'Skirt'?", "id": "Rok" },
    { "en": "Kata Baku Dari 'Skull'?", "id": "Tengkorak" },
    { "en": "Kata Baku Dari 'Sky'?", "id": "Langit" },
    { "en": "Kata Baku Dari 'Skyscraper'?", "id": "Pencakar Langit" },
    { "en": "Kata Baku Dari 'Slam'?", "id": "Banting" },
    { "en": "Kata Baku Dari 'Slander'?", "id": "Fitnah" },
    { "en": "Kata Baku Dari 'Slang'?", "id": "Bahasa Gaul" },
    { "en": "Kata Baku Dari 'Slap'?", "id": "Tamparan" },
    { "en": "Kata Baku Dari 'Slash'?", "id": "Garis Miring" },
    { "en": "Kata Baku Dari 'Slate'?", "id": "Batu Tulis" },
    { "en": "Kata Baku Dari 'Slaughter'?", "id": "Pembantaian" },
    { "en": "Kata Baku Dari 'Slave'?", "id": "Budak" },
    { "en": "Kata Baku Dari 'Sled'?", "id": "Kereta Luncur" },
    { "en": "Kata Baku Dari 'Sleep'?", "id": "Tidur" },
    { "en": "Kata Baku Dari 'Sleeve'?", "id": "Lengan Baju" },
    { "en": "Kata Baku Dari 'Slice'?", "id": "Irisan" },
    { "en": "Kata Baku Dari 'Slight'?", "id": "Sedikit" },
    { "en": "Kata Baku Dari 'Slim'?", "id": "Ramping" },
    { "en": "Kata Baku Dari 'Slime'?", "id": "Lendir" },
    { "en": "Kata Baku Dari 'Sling'?", "id": "Gendongan" },
    { "en": "Kata Baku Dari 'Slip'?", "id": "Selip" },
    { "en": "Kata Baku Dari 'Slippers'?", "id": "Sandal" },
    { "en": "Kata Baku Dari 'Slippery'?", "id": "Licin" },
    { "en": "Kata Baku Dari 'Slit'?", "id": "Celah" },
    { "en": "Kata Baku Dari 'Slope'?", "id": "Lereng" },
    { "en": "Kata Baku Dari 'Slot'?", "id": "Slot" },
    { "en": "Kata Baku Dari 'Slow'?", "id": "Lambat" },
    { "en": "Kata Baku Dari 'Slum'?", "id": "Kawasan Kumuh" },
    { "en": "Kata Baku Dari 'Slump'?", "id": "Kemerosotan" },
    { "en": "Kata Baku Dari 'Small'?", "id": "Kecil" },
    { "en": "Kata Baku Dari 'Smart'?", "id": "Pintar" },
    { "en": "Kata Baku Dari 'Smash'?", "id": "Smash" },
    { "en": "Kata Baku Dari 'Smear'?", "id": "Noda" },
    { "en": "Kata Baku Dari 'Smell'?", "id": "Bau" },
    { "en": "Kata Baku Dari 'Smile'?", "id": "Senyum" },
    { "en": "Kata Baku Dari 'Smoke'?", "id": "Asap" },
    { "en": "Kata Baku Dari 'Smooth'?", "id": "Halus" },
    { "en": "Kata Baku Dari 'Snail'?", "id": "Siput" },
    { "en": "Kata Baku Dari 'Snake'?", "id": "Ular" },
    { "en": "Kata Baku Dari 'Snap'?", "id": "Patah" },
    { "en": "Kata Baku Dari 'Snare'?", "id": "Perangkap" },
    { "en": "Kata Baku Dari 'Snatch'?", "id": "Renggut" },
    { "en": "Kata Baku Dari 'Sneak'?", "id": "Mengendap-endap" },
    { "en": "Kata Baku Dari 'Sneeze'?", "id": "Bersin" },
    { "en": "Kata Baku Dari 'Sniff'?", "id": "Mendengus" },
    { "en": "Kata Baku Dari 'Snore'?", "id": "Mendengkur" },
    { "en": "Kata Baku Dari 'Snow'?", "id": "Salju" },
    { "en": "Kata Baku Dari 'Soak'?", "id": "Rendam" },
    { "en": "Kata Baku Dari 'Soap'?", "id": "Sabun" },
    { "en": "Kata Baku Dari 'Soar'?", "id": "Membubung" },
    { "en": "Kata Baku Dari 'Sob'?", "id": "Isak" },
    { "en": "Kata Baku Dari 'Social'?", "id": "Sosial" },
    { "en": "Kata Baku Dari 'Society'?", "id": "Masyarakat" },
    { "en": "Kata Baku Dari 'Sociology'?", "id": "Sosiologi" },
    { "en": "Kata Baku Dari 'Sock'?", "id": "Kaus Kaki" },
    { "en": "Kata Baku Dari 'Socket'?", "id": "Soket" },
    { "en": "Kata Baku Dari 'Soda'?", "id": "Soda" },
    { "en": "Kata Baku Dari 'Sofa'?", "id": "Sofa" },
    { "en": "Kata Baku Dari 'Soft'?", "id": "Lembut" },
    { "en": "Kata Baku Dari 'Soil'?", "id": "Tanah" },
    { "en": "Kata Baku Dari 'Solar'?", "id": "Tenaga Surya" },
    { "en": "Kata Baku Dari 'Soldier'?", "id": "Prajurit" },
    { "en": "Kata Baku Dari 'Sole'?", "id": "Sol" },
    { "en": "Kata Baku Dari 'Solid'?", "id": "Padat" },
    { "en": "Kata Baku Dari 'Solo'?", "id": "Solo" },
    { "en": "Kata Baku Dari 'Solitude'?", "id": "Kesendirian" },
    { "en": "Kata Baku Dari 'Solution'?", "id": "Solusi" },
    { "en": "Kata Baku Dari 'Solve'?", "id": "Pecahkan" },
    { "en": "Kata Baku Dari 'Somber'?", "id": "Muram" },
    { "en": "Kata Baku Dari 'Some'?", "id": "Beberapa" },
    { "en": "Kata Baku Dari 'Son'?", "id": "Anak Laki-laki" },
    { "en": "Kata Baku Dari 'Song'?", "id": "Lagu" },
    { "en": "Kata Baku Dari 'Soon'?", "id": "Segera" },
    { "en": "Kata Baku Dari 'Soot'?", "id": "Jelaga" },
    { "en": "Kata Baku Dari 'Soprano'?", "id": "Sopran" },
    { "en": "Kata Baku Dari 'Sore'?", "id": "Luka" },
    { "en": "Kata Baku Dari 'Sorrow'?", "id": "Dukacita" },
    { "en": "Kata Baku Dari 'Sorry'?", "id": "Maaf" },
    { "en": "Kata Baku Dari 'Sort'?", "id": "Jenis" },
    { "en": "Kata Baku Dari 'Soul'?", "id": "Jiwa" },
    { "en": "Kata Baku Dari 'Sound'?", "id": "Suara" },
    { "en": "Kata Baku Dari 'Soup'?", "id": "Sup" },
    { "en": "Kata Baku Dari 'Sour'?", "id": "Asam" },
    { "en": "Kata Baku Dari 'Source'?", "id": "Sumber" },
    { "en": "Kata Baku Dari 'South'?", "id": "Selatan" },
    { "en": "Kata Baku Dari 'Sovereignty'?", "id": "Kedaulatan" },
    { "en": "Kata Baku Dari 'Sow'?", "id": "Tabur" },
    { "en": "Kata Baku Dari 'Space'?", "id": "Luar Angkasa" },
    { "en": "Kata Baku Dari 'Spade'?", "id": "Sekop" },
    { "en": "Kata Baku Dari 'Span'?", "id": "Rentang" },
    { "en": "Kata Baku Dari 'Spare'?", "id": "Cadangan" },
    { "en": "Kata Baku Dari 'Spark'?", "id": "Percikan" },
    { "en": "Kata Baku Dari 'Sparrow'?", "id": "Burung Gereja" },
    { "en": "Kata Baku Dari 'Speak'?", "id": "Bicara" },
    { "en": "Kata Baku Dari 'Spear'?", "id": "Tombak" },
    { "en": "Kata Baku Dari 'Specialist'?", "id": "Spesialis" },
    { "en": "Kata Baku Dari 'Species'?", "id": "Spesies" },
    { "en": "Kata Baku Dari 'Specific'?", "id": "Spesifik" },
    { "en": "Kata Baku Dari 'Specimen'?", "id": "Spesimen" },
    { "en": "Kata Baku Dari 'Spectacle'?", "id": "Tontonan" },
    { "en": "Kata Baku Dari 'Spectator'?", "id": "Penonton" },
    { "en": "Kata Baku Dari 'Spectrum'?", "id": "Spektrum" },
    { "en": "Kata Baku Dari 'Speculation'?", "id": "Spekulasi" },
    { "en": "Kata Baku Dari 'Speech'?", "id": "Pidato" },
    { "en": "Kata Baku Dari 'Speed'?", "id": "Kecepatan" },
    { "en": "Kata Baku Dari 'Spell'?", "id": "Eja" },
    { "en": "Kata Baku Dari 'Spend'?", "id": "Menghabiskan" },
    { "en": "Kata Baku Dari 'Sperm'?", "id": "Sperma" },
    { "en": "Kata Baku Dari 'Sphere'?", "id": "Lingkup" },
    { "en": "Kata Baku Dari 'Spice'?", "id": "Rempah-rempah" },
    { "en": "Kata Baku Dari 'Spider'?", "id": "Laba-laba" },
    { "en": "Kata Baku Dari 'Spike'?", "id": "Paku" },
    { "en": "Kata Baku Dari 'Spill'?", "id": "Tumpahan" },
    { "en": "Kata Baku Dari 'Spin'?", "id": "Putaran" },
    { "en": "Kata Baku Dari 'Spinach'?", "id": "Bayam" },
    { "en": "Kata Baku Dari 'Spine'?", "id": "Tulang Punggung" },
    { "en": "Kata Baku Dari 'Spiral'?", "id": "Spiral" },
    { "en": "Kata Baku Dari 'Spirit'?", "id": "Semangat" },
    { "en": "Kata Baku Dari 'Spit'?", "id": "Ludah" },
    { "en": "Kata Baku Dari 'Spite'?", "id": "Dengki" },
    { "en": "Kata Baku Dari 'Splash'?", "id": "Cipratan" },
    { "en": "Kata Baku Dari 'Spleen'?", "id": "Limpa" },
    { "en": "Kata Baku Dari 'Splendid'?", "id": "Megah" },
    { "en": "Kata Baku Dari 'Splinter'?", "id": "Serpihan" },
    { "en": "Kata Baku Dari 'Split'?", "id": "Membelah" },
    { "en": "Kata Baku Dari 'Spoil'?", "id": "Manja" },
    { "en": "Kata Baku Dari 'Spoke'?", "id": "Jari-jari" },
    { "en": "Kata Baku Dari 'Sponge'?", "id": "Spons" },
    { "en": "Kata Baku Dari 'Spontaneous'?", "id": "Spontan" },
    { "en": "Kata Baku Dari 'Spool'?", "id": "Gelendong" },
    { "en": "Kata Baku Dari 'Spoon'?", "id": "Sendok" },
    { "en": "Kata Baku Dari 'Spore'?", "id": "Spora" },
    { "en": "Kata Baku Dari 'Sport'?", "id": "Olahraga" },
    { "en": "Kata Baku Dari 'Spot'?", "id": "Bintik" },
    { "en": "Kata Baku Dari 'Spouse'?", "id": "Pasangan" },
    { "en": "Kata Baku Dari 'Sprain'?", "id": "Keseleo" },
    { "en": "Kata Baku Dari 'Spray'?", "id": "Semprotan" },
    { "en": "Kata Baku Dari 'Spread'?", "id": "Penyebaran" },
    { "en": "Kata Baku Dari 'Spring'?", "id": "Pegas" },
    { "en": "Kata Baku Dari 'Sprinkle'?", "id": "Taburan" },
    { "en": "Kata Baku Dari 'Sprint'?", "id": "Lari Cepat" },
    { "en": "Kata Baku Dari 'Sprout'?", "id": "Tunas" },
    { "en": "Kata Baku Dari 'Spur'?", "id": "Taji" },
    { "en": "Kata Baku Dari 'Spy'?", "id": "Mata-mata" },
    { "en": "Kata Baku Dari 'Squad'?", "id": "Skuad" },
    { "en": "Kata Baku Dari 'Square'?", "id": "Persegi" },
    { "en": "Kata Baku Dari 'Squash'?", "id": "Labu" },
    { "en": "Kata Baku Dari 'Squat'?", "id": "Jongkok" },
    { "en": "Kata Baku Dari 'Squeeze'?", "id": "Peras" },
    { "en": "Kata Baku Dari 'Squid'?", "id": "Cumi-cumi" },
    { "en": "Kata Baku Dari 'Squirrel'?", "id": "Tupai" },
    { "en": "Kata Baku Dari 'Stab'?", "id": "Tikaman" },
    { "en": "Kata Baku Dari 'Stability'?", "id": "Stabilitas" },
    { "en": "Kata Baku Dari 'Stable'?", "id": "Stabil" },
    { "en": "Kata Baku Dari 'Stack'?", "id": "Tumpukan" },
    { "en": "Kata Baku Dari 'Stadium'?", "id": "Stadion" },
    { "en": "Kata Baku Dari 'Stage'?", "id": "Panggung" },
    { "en": "Kata Baku Dari 'Stagger'?", "id": "Terhuyung-huyung" },
    { "en": "Kata Baku Dari 'Stain'?", "id": "Noda" },
    { "en": "Kata Baku Dari 'Stair'?", "id": "Anak Tangga" },
    { "en": "Kata Baku Dari 'Stake'?", "id": "Taruhan" },
    { "en": "Kata Baku Dari 'Stale'?", "id": "Basi" },
    { "en": "Kata Baku Dari 'Stalk'?", "id": "Tangkai" },
    { "en": "Kata Baku Dari 'Stall'?", "id": "Kios" },
    { "en": "Kata Baku Dari 'Stamen'?", "id": "Benang Sari" },
    { "en": "Kata Baku Dari 'Stamina'?", "id": "Stamina" },
    { "en": "Kata Baku Dari 'Stamp'?", "id": "Stempel" },
    { "en": "Kata Baku Dari 'Stand'?", "id": "Stan" },
    { "en": "Kata Baku Dari 'Standard'?", "id": "Standar" },
    { "en": "Kata Baku Dari 'Star'?", "id": "Bintang" },
    { "en": "Kata Baku Dari 'Starch'?", "id": "Pati" },
    { "en": "Kata Baku Dari 'Stare'?", "id": "Tatapan" },
    { "en": "Kata Baku Dari 'Starvation'?", "id": "Kelaparan" },
    { "en": "Kata Baku Dari 'State'?", "id": "Negara" },
    { "en": "Kata Baku Dari 'Statement'?", "id": "Pernyataan" },
    { "en": "Kata Baku Dari 'Station'?", "id": "Stasiun" },
    { "en": "Kata Baku Dari 'Stationary'?", "id": "Stasioner" },
    { "en": "Kata Baku Dari 'Stationery'?", "id": "Alat Tulis" },
    { "en": "Kata Baku Dari 'Statistics'?", "id": "Statistika" },
    { "en": "Kata Baku Dari 'Statue'?", "id": "Patung" },
    { "en": "Kata Baku Dari 'Status'?", "id": "Status" },
    { "en": "Kata Baku Dari 'Statute'?", "id": "Undang-undang" },
    { "en": "Kata Baku Dari 'Stay'?", "id": "Tinggal" },
    { "en": "Kata Baku Dari 'Steadfast'?", "id": "Teguh" },
    { "en": "Kata Baku Dari 'Steady'?", "id": "Stabil" },
    { "en": "Kata Baku Dari 'Steal'?", "id": "Curi" },
    { "en": "Kata Baku Dari 'Steam'?", "id": "Uap" },
    { "en": "Kata Baku Dari 'Steel'?", "id": "Baja" },
    { "en": "Kata Baku Dari 'Steep'?", "id": "Curam" },
    { "en": "Kata Baku Dari 'Steer'?", "id": "Kemudikan" },
    { "en": "Kata Baku Dari 'Stem'?", "id": "Batang" },
    { "en": "Kata Baku Dari 'Step'?", "id": "Langkah" },
    { "en": "Kata Baku Dari 'Stereo'?", "id": "Stereo" },
    { "en": "Kata Baku Dari 'Sterile'?", "id": "Steril" },
    { "en": "Kata Baku Dari 'Stern'?", "id": "Keras" },
    { "en": "Kata Baku Dari 'Stethoscope'?", "id": "Stetoskop" },
    { "en": "Kata Baku Dari 'Stew'?", "id": "Rebusan" },
    { "en": "Kata Baku Dari 'Steward'?", "id": "Pramugara" },
    { "en": "Kata Baku Dari 'Stick'?", "id": "Tongkat" },
    { "en": "Kata Baku Dari 'Stiff'?", "id": "Kaku" },
    { "en": "Kata Baku Dari 'Stigma'?", "id": "Stigma" },
    { "en": "Kata Baku Dari 'Still'?", "id": "Masih" },
    { "en": "Kata Baku Dari 'Stimulant'?", "id": "Stimulan" },
    { "en": "Kata Baku Dari 'Stimulation'?", "id": "Stimulasi" },
    { "en": "Kata Baku Dari 'Sting'?", "id": "Sengat" },
    { "en": "Kata Baku Dari 'Stink'?", "id": "Bau Busuk" },
    { "en": "Kata Baku Dari 'Stir'?", "id": "Aduk" },
    { "en": "Kata Baku Dari 'Stitch'?", "id": "Jahitan" },
    { "en": "Kata Baku Dari 'Stocking'?", "id": "Stoking" },
    { "en": "Kata Baku Dari 'Stomach'?", "id": "Perut" },
    { "en": "Kata Baku Dari 'Stone'?", "id": "Batu" },
    { "en": "Kata Baku Dari 'Stool'?", "id": "Bangku" },
    { "en": "Kata Baku Dari 'Storage'?", "id": "Penyimpanan" },
    { "en": "Kata Baku Dari 'Store'?", "id": "Toko" },
    { "en": "Kata Baku Dari 'Stork'?", "id": "Bangau" },
    { "en": "Kata Baku Dari 'Storm'?", "id": "Badai" },
    { "en": "Kata Baku Dari 'Story'?", "id": "Cerita" },
    { "en": "Kata Baku Dari 'Stove'?", "id": "Kompor" },
    { "en": "Kata Baku Dari 'Straight'?", "id": "Lurus" },
    { "en": "Kata Baku Dari 'Strain'?", "id": "Ketegangan" },
    { "en": "Kata Baku Dari 'Strait'?", "id": "Selat" },
    { "en": "Kata Baku Dari 'Strand'?", "id": "Helai" },
    { "en": "Kata Baku Dari 'Strange'?", "id": "Aneh" },
    { "en": "Kata Baku Dari 'Stranger'?", "id": "Orang Asing" },
    { "en": "Kata Baku Dari 'Strap'?", "id": "Tali" },
    { "en": "Kata Baku Dari 'Strategy'?", "id": "Strategi" },
    { "en": "Kata Baku Dari 'Straw'?", "id": "Sedotan" },
    { "en": "Kata Baku Dari 'Strawberry'?", "id": "Stroberi" },
    { "en": "Kata Baku Dari 'Stray'?", "id": "Tersesat" },
    { "en": "Kata Baku Dari 'Stream'?", "id": "Aliran" },
    { "en": "Kata Baku Dari 'Street'?", "id": "Jalan" },
    { "en": "Kata Baku Dari 'Strength'?", "id": "Kekuatan" },
    { "en": "Kata Baku Dari 'Stretch'?", "id": "Peregangan" },
    { "en": "Kata Baku Dari 'Strict'?", "id": "Ketat" },
    { "en": "Kata Baku Dari 'Stride'?", "id": "Langkah" },
    { "en": "Kata Baku Dari 'Strike'?", "id": "Mogok" },
    { "en": "Kata Baku Dari 'String'?", "id": "Benang" },
    { "en": "Kata Baku Dari 'Strip'?", "id": "Jalur" },
    { "en": "Kata Baku Dari 'Stripe'?", "id": "Garis" },
    { "en": "Kata Baku Dari 'Strive'?", "id": "Berjuang" },
    { "en": "Kata Baku Dari 'Stroll'?", "id": "Jalan-jalan" },
    { "en": "Kata Baku Dari 'Strong'?", "id": "Kuat" },
    { "en": "Kata Baku Dari 'Struggle'?", "id": "Perjuangan" },
    { "en": "Kata Baku Dari 'Stubborn'?", "id": "Keras Kepala" },
    { "en": "Kata Baku Dari 'Student'?", "id": "Mahasiswa" },
    { "en": "Kata Baku Dari 'Study'?", "id": "Belajar" },
    { "en": "Kata Baku Dari 'Stuff'?", "id": "Barang" },
    { "en": "Kata Baku Dari 'Stumble'?", "id": "Tersandung" },
    { "en": "Kata Baku Dari 'Stump'?", "id": "Tunggul" },
    { "en": "Kata Baku Dari 'Stun'?", "id": "Memesona" },
    { "en": "Kata Baku Dari 'Stupid'?", "id": "Bodoh" },
    { "en": "Kata Baku Dari 'Sturdy'?", "id": "Kuat" },
    { "en": "Kata Baku Dari 'Style'?", "id": "Gaya" },
    { "en": "Kata Baku Dari 'Subject'?", "id": "Subjek" },
    { "en": "Kata Baku Dari 'Submission'?", "id": "Penyerahan" },
    { "en": "Kata Baku Dari 'Submit'?", "id": "Kirim" },
    { "en": "Kata Baku Dari 'Subordinate'?", "id": "Bawahan" },
    { "en": "Kata Baku Dari 'Substitute'?", "id": "Pengganti" },
    { "en": "Kata Baku Dari 'Subtle'?", "id": "Halus" },
    { "en": "Kata Baku Dari 'Suburb'?", "id": "Pinggiran Kota" },
    { "en": "Kata Baku Dari 'Subway'?", "id": "Kereta Bawah Tanah" },
    { "en": "Kata Baku Dari 'Succeed'?", "id": "Berhasil" },
    { "en": "Kata Baku Dari 'Success'?", "id": "Kesuksesan" },
    { "en": "Kata Baku Dari 'Succession'?", "id": "Suksesi" },
    { "en": "Kata Baku Dari 'Successor'?", "id": "Penerus" },
    { "en": "Kata Baku Dari 'Suck'?", "id": "Isap" },
    { "en": "Kata Baku Dari 'Sudden'?", "id": "Tiba-tiba" },
    { "en": "Kata Baku Dari 'Suffer'?", "id": "Menderita" },
    { "en": "Kata Baku Dari 'Sugar'?", "id": "Gula" },
    { "en": "Kata Baku Dari 'Suggest'?", "id": "Sarankan" },
    { "en": "Kata Baku Dari 'Suggestion'?", "id": "Saran" },
    { "en": "Kata Baku Dari 'Suicide'?", "id": "Bunuh Diri" },
    { "en": "Kata Baku Dari 'Suit'?", "id": "Setelan" },
    { "en": "Kata Baku Dari 'Suitable'?", "id": "Cocok" },
    { "en": "Kata Baku Dari 'Suitcase'?", "id": "Koper" },
    { "en": "Kata Baku Dari 'Suite'?", "id": "Suite" },
    { "en": "Kata Baku Dari 'Sulphur'?", "id": "Belerang" },
    { "en": "Kata Baku Dari 'Sum'?", "id": "Jumlah" },
    { "en": "Kata Baku Dari 'Summary'?", "id": "Ringkasan" },
    { "en": "Kata Baku Dari 'Summer'?", "id": "Musim Panas" },
    { "en": "Kata Baku Dari 'Summit'?", "id": "Puncak" },
    { "en": "Kata Baku Dari 'Sun'?", "id": "Matahari" },
    { "en": "Kata Baku Dari 'Sunday'?", "id": "Minggu" },
    { "en": "Kata Baku Dari 'Sunlight'?", "id": "Sinar Matahari" },
    { "en": "Kata Baku Dari 'Sunrise'?", "id": "Matahari Terbit" },
    { "en": "Kata Baku Dari 'Sunset'?", "id": "Matahari Terbenam" },
    { "en": "Kata Baku Dari 'Sunshine'?", "id": "Sinar Mentari" },
    { "en": "Kata Baku Dari 'Super'?", "id": "Super" },
    { "en": "Kata Baku Dari 'Superb'?", "id": "Luar Biasa" },
    { "en": "Kata Baku Dari 'Superior'?", "id": "Superior" },
    { "en": "Kata Baku Dari 'Superstition'?", "id": "Takhayul" },
    { "en": "Kata Baku Dari 'Supervision'?", "id": "Supervisi" },
    { "en": "Kata Baku Dari 'Supervisor'?", "id": "Supervisor" },
    { "en": "Kata Baku Dari 'Supper'?", "id": "Makan Malam" },
    { "en": "Kata Baku Dari 'Supplement'?", "id": "Suplemen" },
    { "en": "Kata Baku Dari 'Supply'?", "id": "Pasokan" },
    { "en": "Kata Baku Dari 'Support'?", "id": "Dukungan" },
    { "en": "Kata Baku Dari 'Suppose'?", "id": "Misalkan" },
    { "en": "Kata Baku Dari 'Supreme'?", "id": "Tertinggi" },
    { "en": "Kata Baku Dari 'Sure'?", "id": "Yakin" },
    { "en": "Kata Baku Dari 'Surface'?", "id": "Permukaan" },
    { "en": "Kata Baku Dari 'Surgeon'?", "id": "Ahli Bedah" },
    { "en": "Kata Baku Dari 'Surgery'?", "id": "Operasi" },
    { "en": "Kata Baku Dari 'Surname'?", "id": "Nama Keluarga" },
    { "en": "Kata Baku Dari 'Surpass'?", "id": "Melebihi" },
    { "en": "Kata Baku Dari 'Surplus'?", "id": "Surplus" },
    { "en": "Kata Baku Dari 'Surrender'?", "id": "Menyerah" },
    { "en": "Kata Baku Dari 'Surround'?", "id": "Mengelilingi" },
    { "en": "Kata Baku Dari 'Surveillance'?", "id": "Pengawasan" },
    { "en": "Kata Baku Dari 'Survival'?", "id": "Kelangsungan Hidup" },
    { "en": "Kata Baku Dari 'Survive'?", "id": "Bertahan" },
    { "en": "Kata Baku Dari 'Survivor'?", "id": "Penyintas" },
    { "en": "Kata Baku Dari 'Suspect'?", "id": "Tersangka" },
    { "en": "Kata Baku Dari 'Suspend'?", "id": "Menangguhkan" },
    { "en": "Kata Baku Dari 'Suspense'?", "id": "Ketegangan" },
    { "en": "Kata Baku Dari 'Suspicion'?", "id": "Kecurigaan" },
    { "en": "Kata Baku Dari 'Swallow'?", "id": "Menelan" },
    { "en": "Kata Baku Dari 'Swamp'?", "id": "Rawa" },
    { "en": "Kata Baku Dari 'Swan'?", "id": "Angsa" },
    { "en": "Kata Baku Dari 'Swarm'?", "id": "Kawanan" },
    { "en": "Kata Baku Dari 'Sway'?", "id": "Bergoyang" },
    { "en": "Kata Baku Dari 'Swear'?", "id": "Bersumpah" },
    { "en": "Kata Baku Dari 'Sweat'?", "id": "Keringat" },
    { "en": "Kata Baku Dari 'Sweep'?", "id": "Sapu" },
    { "en": "Kata Baku Dari 'Sweet'?", "id": "Manis" },
    { "en": "Kata Baku Dari 'Swell'?", "id": "Bengkak" },
    { "en": "Kata Baku Dari 'Swift'?", "id": "Cepat" },
    { "en": "Kata Baku Dari 'Swim'?", "id": "Berenang" },
    { "en": "Kata Baku Dari 'Swine'?", "id": "Babi" },
    { "en": "Kata Baku Dari 'Swing'?", "id": "Ayunan" },
    { "en": "Kata Baku Dari 'Switch'?", "id": "Sakelar" },
    { "en": "Kata Baku Dari 'Swoop'?", "id": "Menukik" },
    { "en": "Kata Baku Dari 'Sword'?", "id": "Pedang" },
    { "en": "Kata Baku Dari 'Syllable'?", "id": "Suku Kata" },
    { "en": "Kata Baku Dari 'Symbol'?", "id": "Simbol" },
    { "en": "Kata Baku Dari 'Symmetry'?", "id": "Simetri" },
    { "en": "Kata Baku Dari 'Sympathy'?", "id": "Simpati" },
    { "en": "Kata Baku Dari 'Symphony'?", "id": "Simfoni" },
    { "en": "Kata Baku Dari 'Symposium'?", "id": "Simposium" },
    { "en": "Kata Baku Dari 'Symptom'?", "id": "Gejala" },
    { "en": "Kata Baku Dari 'Syndicate'?", "id": "Sindikat" },
    { "en": "Kata Baku Dari 'Synonym'?", "id": "Sinonim" },
    { "en": "Kata Baku Dari 'Synopsis'?", "id": "Sinopsis" },
    { "en": "Kata Baku Dari 'Table'?", "id": "Meja" },
    { "en": "Kata Baku Dari 'Tablet'?", "id": "Tablet" },
    { "en": "Kata Baku Dari 'Taboo'?", "id": "Tabu" },
    { "en": "Kata Baku Dari 'Tackle'?", "id": "Tekel" },
    { "en": "Kata Baku Dari 'Tactics'?", "id": "Taktik" },
    { "en": "Kata Baku Dari 'Tail'?", "id": "Ekor" },
    { "en": "Kata Baku Dari 'Tailor'?", "id": "Penjahit" },
    { "en": "Kata Baku Dari 'Take'?", "id": "Ambil" },
    { "en": "Kata Baku Dari 'Tale'?", "id": "Dongeng" },
    { "en": "Kata Baku Dari 'Talent'?", "id": "Bakat" },
    { "en": "Kata Baku Dari 'Talk'?", "id": "Bicara" },
    { "en": "Kata Baku Dari 'Tall'?", "id": "Tinggi" },
    { "en": "Kata Baku Dari 'Talon'?", "id": "Cakar" },
    { "en": "Kata Baku Dari 'Tambourine'?", "id": "Rebana" },
    { "en": "Kata Baku Dari 'Tame'?", "id": "Jinak" },
    { "en": "Kata Baku Dari 'Tan'?", "id": "Cokelat" },
    { "en": "Kata Baku Dari 'Tangerine'?", "id": "Jeruk" },
    { "en": "Kata Baku Dari 'Angle'?", "id": "Sudut" },
    { "en": "Kata Baku Dari 'Animal'?", "id": "Hewan" },
    { "en": "Kata Baku Dari 'Ankle'?", "id": "Pergelangan Kaki" },
    { "en": "Kata Baku Dari 'Announce'?", "id": "Umumkan" },
    { "en": "Kata Baku Dari 'Annoy'?", "id": "Mengganggu" },
    { "en": "Kata Baku Dari 'Annual'?", "id": "Tahunan" },
    { "en": "Kata Baku Dari 'Anonymous'?", "id": "Anonim" },
    { "en": "Kata Baku Dari 'Another'?", "id": "Yang Lain" },
    { "en": "Kata Baku Dari 'Answer'?", "id": "Jawaban" },
    { "en": "Kata Baku Dari 'Ant'?", "id": "Semut" },
    { "en": "Kata Baku Dari 'Antagonist'?", "id": "Antagonis" },
    { "en": "Kata Baku Dari 'Antarctic'?", "id": "Antartika" },
    { "en": "Kata Baku Dari 'Antelope'?", "id": "Antelop" },
    { "en": "Kata Baku Dari 'Anthem'?", "id": "Lagu Kebangsaan" },
    { "en": "Kata Baku Dari 'Anthology'?", "id": "Antologi" },
    { "en": "Kata Baku Dari 'Anthropology'?", "id": "Antropologi" },
    { "en": "Kata Baku Dari 'Antibody'?", "id": "Antibodi" },
    { "en": "Kata Baku Dari 'Antic'?", "id": "Jenaka" },
    { "en": "Kata Baku Dari 'Antique'?", "id": "Antik" },
    { "en": "Kata Baku Dari 'Antonym'?", "id": "Antonim" },
    { "en": "Kata Baku Dari 'Anus'?", "id": "Anus" },
    { "en": "Kata Baku Dari 'Anvil'?", "id": "Landasan" },
    { "en": "Kata Baku Dari 'Anxious'?", "id": "Cemas" },
    { "en": "Kata Baku Dari 'Any'?", "id": "Apapun" },
    { "en": "Kata Baku Dari 'Anybody'?", "id": "Siapapun" },
    { "en": "Kata Baku Dari 'Apart'?", "id": "Terpisah" },
    { "en": "Kata Baku Dari 'Ape'?", "id": "Kera" },
    { "en": "Kata Baku Dari 'Apostle'?", "id": "Rasul" },
    { "en": "Kata Baku Dari 'Apparatus'?", "id": "Aparatus" },
    { "en": "Kata Baku Dari 'Apparel'?", "id": "Pakaian" },
    { "en": "Kata Baku Dari 'Apparent'?", "id": "Jelas" },
    { "en": "Kata Baku Dari 'Appeal'?", "id": "Daya Tarik" },
    { "en": "Kata Baku Dari 'Appear'?", "id": "Muncul" },
    { "en": "Kata Baku Dari 'Appearance'?", "id": "Penampilan" },
    { "en": "Kata Baku Dari 'Appendix'?", "id": "Lampiran" },
    { "en": "Kata Baku Dari 'Applaud'?", "id": "Tepuk Tangan" },
    { "en": "Kata Baku Dari 'Apple'?", "id": "Apel" },
    { "en": "Kata Baku Dari 'Appliance'?", "id": "Peralatan" },
    { "en": "Kata Baku Dari 'Applicant'?", "id": "Pelamar" },
    { "en": "Kata Baku Dari 'Apply'?", "id": "Mendaftar" },
    { "en": "Kata Baku Dari 'Appoint'?", "id": "Menunjuk" },
    { "en": "Kata Baku Dari 'Appreciation'?", "id": "Apresiasi" },
    { "en": "Kata Baku Dari 'Approach'?", "id": "Pendekatan" },
    { "en": "Kata Baku Dari 'Appropriate'?", "id": "Sesuai" },
    { "en": "Kata Baku Dari 'Approval'?", "id": "Persetujuan" },
    { "en": "Kata Baku Dari 'Approve'?", "id": "Setuju" },
    { "en": "Kata Baku Dari 'Approximate'?", "id": "Perkiraan" },
    { "en": "Kata Baku Dari 'Apricot'?", "id": "Aprikot" },
    { "en": "Kata Baku Dari 'April'?", "id": "April" },
    { "en": "Kata Baku Dari 'Apron'?", "id": "Celemek" },
    { "en": "Kata Baku Dari 'Aptitude'?", "id": "Bakat" },
    { "en": "Kata Baku Dari 'Aqua'?", "id": "Air" },
    { "en": "Kata Baku Dari 'Aqueduct'?", "id": "Akeduk" },
    { "en": "Kata Baku Dari 'Arbitrary'?", "id": "Sewenang-wenang" },
    { "en": "Kata Baku Dari 'Arc'?", "id": "Busur" },
    { "en": "Kata Baku Dari 'Arcade'?", "id": "Arkade" },
    { "en": "Kata Baku Dari 'Arch'?", "id": "Lengkungan" },
    { "en": "Kata Baku Dari 'Archbishop'?", "id": "Uskup Agung" },
    { "en": "Kata Baku Dari 'Archipelago'?", "id": "Nusantara" },
    { "en": "Kata Baku Dari 'Architect'?", "id": "Arsitek" },
    { "en": "Kata Baku Dari 'Arctic'?", "id": "Arktik" },
    { "en": "Kata Baku Dari 'Arena'?", "id": "Arena" },
    { "en": "Kata Baku Dari 'Argument'?", "id": "Argumen" },
    { "en": "Kata Baku Dari 'Arid'?", "id": "Kering" },
    { "en": "Kata Baku Dari 'Aristocracy'?", "id": "Aristokrasi" },
    { "en": "Kata Baku Dari 'Ark'?", "id": "Bahtera" },
    { "en": "Kata Baku Dari 'Arm'?", "id": "Lengan" },
    { "en": "Kata Baku Dari 'Armada'?", "id": "Armada" },
    { "en": "Kata Baku Dari 'Armadillo'?", "id": "Armadillo" },
    { "en": "Kata Baku Dari 'Armament'?", "id": "Persenjataan" },
    { "en": "Kata Baku Dari 'Armchair'?", "id": "Kursi Lengan" },
    { "en": "Kata Baku Dari 'Armor'?", "id": "Baju Zirah" },
    { "en": "Kata Baku Dari 'Armpit'?", "id": "Ketiak" },
    { "en": "Kata Baku Dari 'Army'?", "id": "Tentara" },
    { "en": "Kata Baku Dari 'Around'?", "id": "Sekitar" },
    { "en": "Kata Baku Dari 'Arouse'?", "id": "Membangkitkan" },
    { "en": "Kata Baku Dari 'Arrange'?", "id": "Atur" },
    { "en": "Kata Baku Dari 'Arrangement'?", "id": "Pengaturan" },
    { "en": "Kata Baku Dari 'Arrest'?", "id": "Penangkapan" },
    { "en": "Kata Baku Dari 'Arrival'?", "id": "Kedatangan" },
    { "en": "Kata Baku Dari 'Arrive'?", "id": "Tiba" },
    { "en": "Kata Baku Dari 'Arrogance'?", "id": "Arogansi" },
    { "en": "Kata Baku Dari 'Arrow'?", "id": "Panah" },
    { "en": "Kata Baku Dari 'Arsenal'?", "id": "Arsenal" },
    { "en": "Kata Baku Dari 'Arson'?", "id": "Pembakaran" },
    { "en": "Kata Baku Dari 'Art'?", "id": "Seni" },
    { "en": "Kata Baku Dari 'Articulate'?", "id": "Artikulasi" },
    { "en": "Kata Baku Dari 'Artificial'?", "id": "Buatan" },
    { "en": "Kata Baku Dari 'Artillery'?", "id": "Artileri" },
    { "en": "Kata Baku Dari 'As'?", "id": "Sebagai" },
    { "en": "Kata Baku Dari 'Asbestos'?", "id": "Asbes" },
    { "en": "Kata Baku Dari 'Ascend'?", "id": "Naik" },
    { "en": "Kata Baku Dari 'Ash'?", "id": "Abu" },
    { "en": "Kata Baku Dari 'Ashamed'?", "id": "Malu" },
    { "en": "Kata Baku Dari 'Aside'?", "id": "Di Samping" },
    { "en": "Kata Baku Dari 'Ask'?", "id": "Tanya" },
    { "en": "Kata Baku Dari 'Asleep'?", "id": "Tertidur" },
    { "en": "Kata Baku Dari 'Asparagus'?", "id": "Asparagus" },
    { "en": "Kata Baku Dari 'Aspirin'?", "id": "Aspirin" },
    { "en": "Kata Baku Dari 'Ass'?", "id": "Keledai" },
    { "en": "Kata Baku Dari 'Assassin'?", "id": "Pembunuh" },
    { "en": "Kata Baku Dari 'Assault'?", "id": "Serangan" },
    { "en": "Kata Baku Dari 'Assemble'?", "id": "Merakit" },
    { "en": "Kata Baku Dari 'Assembly'?", "id": "Perakitan" },
    { "en": "Kata Baku Dari 'Assert'?", "id": "Menegaskan" },
    { "en": "Kata Baku Dari 'Assess'?", "id": "Menilai" },
    { "en": "Kata Baku Dari 'Assessment'?", "id": "Penilaian" },
    { "en": "Kata Baku Dari 'Assign'?", "id": "Menugaskan" },
    { "en": "Kata Baku Dari 'Assignment'?", "id": "Tugas" },
    { "en": "Kata Baku Dari 'Assist'?", "id": "Membantu" },
    { "en": "Kata Baku Dari 'Assistance'?", "id": "Bantuan" },
    { "en": "Kata Baku Dari 'Associate'?", "id": "Rekan" },
    { "en": "Kata Baku Dari 'Assume'?", "id": "Menganggap" },
    { "en": "Kata Baku Dari 'Assumption'?", "id": "Asumsi" },
    { "en": "Kata Baku Dari 'Assurance'?", "id": "Jaminan" },
    { "en": "Kata Baku Dari 'Asterisk'?", "id": "Tanda Bintang" },
    { "en": "Kata Baku Dari 'Asteroid'?", "id": "Asteroid" },
    { "en": "Kata Baku Dari 'Astonish'?", "id": "Mengejutkan" },
    { "en": "Kata Baku Dari 'Astrology'?", "id": "Astrologi" },
    { "en": "Kata Baku Dari 'Asylum'?", "id": "Suaka" },
    { "en": "Kata Baku Dari 'At'?", "id": "Di" },
    { "en": "Kata Baku Dari 'Atlas'?", "id": "Atlas" },
    { "en": "Kata Baku Dari 'Atom'?", "id": "Atom" },
    { "en": "Kata Baku Dari 'Atrocity'?", "id": "Kekejaman" },
    { "en": "Kata Baku Dari 'Attach'?", "id": "Lampirkan" },
    { "en": "Kata Baku Dari 'Attack'?", "id": "Serangan" },
    { "en": "Kata Baku Dari 'Attain'?", "id": "Mencapai" },
    { "en": "Kata Baku Dari 'Attempt'?", "id": "Upaya" },
    { "en": "Kata Baku Dari 'Attend'?", "id": "Menghadiri" },
    { "en": "Kata Baku Dari 'Attention'?", "id": "Perhatian" },
    { "en": "Kata Baku Dari 'Attic'?", "id": "Loteng" },
    { "en": "Kata Baku Dari 'Attire'?", "id": "Pakaian" },
    { "en": "Kata Baku Dari 'Attitude'?", "id": "Sikap" },
    { "en": "Kata Baku Dari 'Attorney'?", "id": "Pengacara" },
    { "en": "Kata Baku Dari 'Attract'?", "id": "Menarik" },
    { "en": "Kata Baku Dari 'Audacity'?", "id": "Keberanian" },
    { "en": "Kata Baku Dari 'Audition'?", "id": "Audisi" },
    { "en": "Kata Baku Dari 'Auditor'?", "id": "Auditor" },
    { "en": "Kata Baku Dari 'Auditorium'?", "id": "Auditorium" },
    { "en": "Kata Baku Dari 'August'?", "id": "Agustus" },
    { "en": "Kata Baku Dari 'Aunt'?", "id": "Bibi" },
    { "en": "Kata Baku Dari 'Aura'?", "id": "Aura" },
    { "en": "Kata Baku Dari 'Author'?", "id": "Penulis" },
    { "en": "Kata Baku Dari 'Authority'?", "id": "Otoritas" },
    { "en": "Kata Baku Dari 'Autism'?", "id": "Autisme" },
    { "en": "Kata Baku Dari 'Autograph'?", "id": "Tanda Tangan" },
    { "en": "Kata Baku Dari 'Automatic'?", "id": "Otomatis" },
    { "en": "Kata Baku Dari 'Automobile'?", "id": "Mobil" },
    { "en": "Kata Baku Dari 'Autonomous'?", "id": "Otonom" },
    { "en": "Kata Baku Dari 'Autonomy'?", "id": "Otonomi" },
    { "en": "Kata Baku Dari 'Autumn'?", "id": "Musim Gugur" },
    { "en": "Kata Baku Dari 'Auxiliary'?", "id": "Bantu" },
    { "en": "Kata Baku Dari 'Available'?", "id": "Tersedia" },
    { "en": "Kata Baku Dari 'Avalanche'?", "id": "Longsor" },
    { "en": "Kata Baku Dari 'Avenue'?", "id": "Jalan" },
    { "en": "Kata Baku Dari 'Avocado'?", "id": "Alpukat" },
    { "en": "Kata Baku Dari 'Avoid'?", "id": "Hindari" },
    { "en": "Kata Baku Dari 'Awake'?", "id": "Terjaga" },
    { "en": "Kata Baku Dari 'Award'?", "id": "Penghargaan" },
    { "en": "Kata Baku Dari 'Aware'?", "id": "Sadar" },
    { "en": "Kata Baku Dari 'Away'?", "id": "Jauh" },
    { "en": "Kata Baku Dari 'Awesome'?", "id": "Luar Biasa" },
    { "en": "Kata Baku Dari 'Awful'?", "id": "Mengerikan" },
    { "en": "Kata Baku Dari 'Awkward'?", "id": "Canggung" },
    { "en": "Kata Baku Dari 'Axe'?", "id": "Kapak" },
    { "en": "Kata Baku Dari 'Axis'?", "id": "Sumbu" },
    { "en": "Kata Baku Dari 'Azimuth'?", "id": "Azimut" },
    { "en": "Kata Baku Dari 'Baby'?", "id": "Bayi" },
    { "en": "Kata Baku Dari 'Bachelor'?", "id": "Bujangan" },
    { "en": "Kata Baku Dari 'Back'?", "id": "Punggung" },
    { "en": "Kata Baku Dari 'Backdrop'?", "id": "Latar" },
    { "en": "Kata Baku Dari 'Backfire'?", "id": "Efek Bumerang" },
    { "en": "Kata Baku Dari 'Backlash'?", "id": "Reaksi" },
    { "en": "Kata Baku Dari 'Backpack'?", "id": "Ransel" },
    { "en": "Kata Baku Dari 'Backstage'?", "id": "Belakang Panggung" },
    { "en": "Kata Baku Dari 'Backward'?", "id": "Mundur" },
    { "en": "Kata Baku Dari 'Backyard'?", "id": "Halaman Belakang" },
    { "en": "Kata Baku Dari 'Bacon'?", "id": "Daging Babi Asap" },
    { "en": "Kata Baku Dari 'Bacterium'?", "id": "Bakteri" },
    { "en": "Kata Baku Dari 'Bad'?", "id": "Buruk" },
    { "en": "Kata Baku Dari 'Baffle'?", "id": "Membingungkan" },
    { "en": "Kata Baku Dari 'Bag'?", "id": "Tas" },
    { "en": "Kata Baku Dari 'Bail'?", "id": "Jaminan" },
    { "en": "Kata Baku Dari 'Bait'?", "id": "Umpan" },
    { "en": "Kata Baku Dari 'Bake'?", "id": "Panggang" },
    { "en": "Kata Baku Dari 'Baker'?", "id": "Tukang Roti" },
    { "en": "Kata Baku Dari 'Bakery'?", "id": "Toko Roti" },
    { "en": "Kata Baku Dari 'Bald'?", "id": "Botak" },
    { "en": "Kata Baku Dari 'Bale'?", "id": "Bal" },
    { "en": "Kata Baku Dari 'Ball'?", "id": "Bola" },
    { "en": "Kata Baku Dari 'Ballad'?", "id": "Balada" },
    { "en": "Kata Baku Dari 'Ballast'?", "id": "Pemberat" },
    { "en": "Kata Baku Dari 'Ballerina'?", "id": "Balerina" },
    { "en": "Kata Baku Dari 'Ballet'?", "id": "Balet" },
    { "en": "Kata Baku Dari 'Bamboo'?", "id": "Bambu" },
    { "en": "Kata Baku Dari 'Ban'?", "id": "Larang" },
    { "en": "Kata Baku Dari 'Banana'?", "id": "Pisang" },
    { "en": "Kata Baku Dari 'Band'?", "id": "Grup Musik" },
    { "en": "Kata Baku Dari 'Bandage'?", "id": "Perban" },
    { "en": "Kata Baku Dari 'Bandit'?", "id": "Bandit" },
    { "en": "Kata Baku Dari 'Bang'?", "id": "Letusan" },
    { "en": "Kata Baku Dari 'Banish'?", "id": "Buang" },
    { "en": "Kata Baku Dari 'Bank'?", "id": "Bank" },
    { "en": "Kata Baku Dari 'Banner'?", "id": "Spanduk" },
    { "en": "Kata Baku Dari 'Banquet'?", "id": "Perjamuan" },
    { "en": "Kata Baku Dari 'Baptism'?", "id": "Baptis" },
    { "en": "Kata Baku Dari 'Barber'?", "id": "Tukang Cukur" },
    { "en": "Kata Baku Dari 'Bare'?", "id": "Telanjang" },
    { "en": "Kata Baku Dari 'Bargain'?", "id": "Tawar-menawar" },
    { "en": "Kata Baku Dari 'Barge'?", "id": "Tongkang" },
    { "en": "Kata Baku Dari 'Bark'?", "id": "Kulit Kayu" },
    { "en": "Kata Baku Dari 'Barley'?", "id": "Jelai" },
    { "en": "Kata Baku Dari 'Barn'?", "id": "Lumbung" },
    { "en": "Kata Baku Dari 'Barometer'?", "id": "Barometer" },
    { "en": "Kata Baku Dari 'Baron'?", "id": "Baron" },
    { "en": "Kata Baku Dari 'Barracks'?", "id": "Barak" },
    { "en": "Kata Baku Dari 'Barrel'?", "id": "Barel" },
    { "en": "Kata Baku Dari 'Barren'?", "id": "Mandan" },
    { "en": "Kata Baku Dari 'Barrier'?", "id": "Penghalang" },
    { "en": "Kata Baku Dari 'Barter'?", "id": "Tukar-menukar" },
    { "en": "Kata Baku Dari 'Baseball'?", "id": "Bisbol" },
    { "en": "Kata Baku Dari 'Basin'?", "id": "Baskom" },
    { "en": "Kata Baku Dari 'Basis'?", "id": "Dasar" },
    { "en": "Kata Baku Dari 'Basket'?", "id": "Keranjang" },
    { "en": "Kata Baku Dari 'Bass'?", "id": "Bas" },
    { "en": "Kata Baku Dari 'Bat'?", "id": "Kelelawar" },
    { "en": "Kata Baku Dari 'Batch'?", "id": "Kelompok" },
    { "en": "Kata Baku Dari 'Bath'?", "id": "Mandi" },
    { "en": "Kata Baku Dari 'Bathroom'?", "id": "Kamar Mandi" },
    { "en": "Kata Baku Dari 'Batter'?", "id": "Adonan" },
    { "en": "Kata Baku Dari 'Battle'?", "id": "Pertempuran" },
    { "en": "Kata Baku Dari 'Bay'?", "id": "Teluk" },
    { "en": "Kata Baku Dari 'Bayonet'?", "id": "Bayonet" },
    { "en": "Kata Baku Dari 'Beach'?", "id": "Pantai" },
    { "en": "Kata Baku Dari 'Beacon'?", "id": "Suar" },
    { "en": "Kata Baku Dari 'Bead'?", "id": "Manik-manik" },
    { "en": "Kata Baku Dari 'Beak'?", "id": "Paruh" },
    { "en": "Kata Baku Dari 'Beam'?", "id": "Balok" },
    { "en": "Kata Baku Dari 'Bean'?", "id": "Kacang" },
    { "en": "Kata Baku Dari 'Bear'?", "id": "Beruang" },
    { "en": "Kata Baku Dari 'Beard'?", "id": "Janggut" },
    { "en": "Kata Baku Dari 'Beast'?", "id": "Binatang Buas" },
    { "en": "Kata Baku Dari 'Beat'?", "id": "Irama" },
    { "en": "Kata Baku Dari 'Beautiful'?", "id": "Cantik" },
    { "en": "Kata Baku Dari 'Beauty'?", "id": "Kecantikan" },
    { "en": "Kata Baku Dari 'Beaver'?", "id": "Berang-berang" },
    { "en": "Kata Baku Dari 'Because'?", "id": "Karena" },
    { "en": "Kata Baku Dari 'Become'?", "id": "Menjadi" },
    { "en": "Kata Baku Dari 'Bed'?", "id": "Tempat Tidur" },
    { "en": "Kata Baku Dari 'Bedroom'?", "id": "Kamar Tidur" },
    { "en": "Kata Baku Dari 'Bee'?", "id": "Lebah" },
    { "en": "Kata Baku Dari 'Beef'?", "id": "Daging Sapi" },
    { "en": "Kata Baku Dari 'Beer'?", "id": "Bir" },
    { "en": "Kata Baku Dari 'Beetle'?", "id": "Kumbang" },
    { "en": "Kata Baku Dari 'Before'?", "id": "Sebelum" },
    { "en": "Kata Baku Dari 'Beg'?", "id": "Mengemis" },
    { "en": "Kata Baku Dari 'Beggar'?", "id": "Pengemis" },
    { "en": "Kata Baku Dari 'Begin'?", "id": "Mulai" },
    { "en": "Kata Baku Dari 'Beginning'?", "id": "Awal" },
    { "en": "Kata Baku Dari 'Behalf'?", "id": "Atas Nama" },
    { "en": "Kata Baku Dari 'Behave'?", "id": "Berperilaku" },
    { "en": "Kata Baku Dari 'Behind'?", "id": "Di Belakang" },
    { "en": "Kata Baku Dari 'Beige'?", "id": "Krem" },
    { "en": "Kata Baku Dari 'Being'?", "id": "Makhluk" },
    { "en": "Kata Baku Dari 'Belief'?", "id": "Kepercayaan" },
    { "en": "Kata Baku Dari 'Believe'?", "id": "Percaya" },
    { "en": "Kata Baku Dari 'Bell'?", "id": "Lonceng" },
    { "en": "Kata Baku Dari 'Belly'?", "id": "Perut" },
    { "en": "Kata Baku Dari 'Belong'?", "id": "Milik" },
    { "en": "Kata Baku Dari 'Below'?", "id": "Di Bawah" },
    { "en": "Kata Baku Dari 'Belt'?", "id": "Sabuk" },
    { "en": "Kata Baku Dari 'Bench'?", "id": "Bangku" },
    { "en": "Kata Baku Dari 'Bend'?", "id": "Tikungan" },
    { "en": "Kata Baku Dari 'Beneath'?", "id": "Di Bawah" },
    { "en": "Kata Baku Dari 'Benign'?", "id": "Jinak" },
    { "en": "Kata Baku Dari 'Bent'?", "id": "Bengkok" },
    { "en": "Kata Baku Dari 'Berry'?", "id": "Beri" },
    { "en": "Kata Baku Dari 'Berth'?", "id": "Tempat Tidur" },
    { "en": "Kata Baku Dari 'Beside'?", "id": "Di Samping" },
    { "en": "Kata Baku Dari 'Besides'?", "id": "Selain" },
    { "en": "Kata Baku Dari 'Best'?", "id": "Terbaik" },
    { "en": "Kata Baku Dari 'Bet'?", "id": "Taruhan" },
    { "en": "Kata Baku Dari 'Betray'?", "id": "Mengkhianati" },
    { "en": "Kata Baku Dari 'Better'?", "id": "Lebih Baik" },
    { "en": "Kata Baku Dari 'Between'?", "id": "Di Antara" },
    { "en": "Kata Baku Dari 'Beverage'?", "id": "Minuman" },
    { "en": "Kata Baku Dari 'Beyond'?", "id": "Di Luar" },
    { "en": "Kata Baku Dari 'Bias'?", "id": "Bias" },
    { "en": "Kata Baku Dari 'Bicycle'?", "id": "Sepeda" },
    { "en": "Kata Baku Dari 'Big'?", "id": "Besar" },
    { "en": "Kata Baku Dari 'Bike'?", "id": "Sepeda" },
    { "en": "Kata Baku Dari 'Bile'?", "id": "Empedu" },
    { "en": "Kata Baku Dari 'Bilingual'?", "id": "Dua Bahasa" },
    { "en": "Kata Baku Dari 'Bill'?", "id": "Tagihan" },
    { "en": "Kata Baku Dari 'Billion'?", "id": "Miliar" },
    { "en": "Kata Baku Dari 'Bin'?", "id": "Tempat Sampah" },
    { "en": "Kata Baku Dari 'Bind'?", "id": "Mengikat" },
    { "en": "Kata Baku Dari 'Binoculars'?", "id": "Teropong" },
    { "en": "Kata Baku Dari 'Biochemistry'?", "id": "Biokimia" },
    { "en": "Kata Baku Dari 'Biodegradable'?", "id": "Dapat Terurai" },
    { "en": "Kata Baku Dari 'Biography'?", "id": "Biografi" },
    { "en": "Kata Baku Dari 'Biopsy'?", "id": "Biopsi" },
    { "en": "Kata Baku Dari 'Birch'?", "id": "Birch" },
    { "en": "Kata Baku Dari 'Bird'?", "id": "Burung" },
    { "en": "Kata Baku Dari 'Birth'?", "id": "Kelahiran" },
    { "en": "Kata Baku Dari 'Birthday'?", "id": "Ulang Tahun" },
    { "en": "Kata Baku Dari 'Biscuit'?", "id": "Biskuit" },
    { "en": "Kata Baku Dari 'Bisexual'?", "id": "Biseksual" },
    { "en": "Kata Baku Dari 'Bishop'?", "id": "Uskup" },
    { "en": "Kata Baku Dari 'Bison'?", "id": "Bison" },
    { "en": "Kata Baku Dari 'Bit'?", "id": "Bit" },
    { "en": "Kata Baku Dari 'Bite'?", "id": "Gigitan" },
    { "en": "Kata Baku Dari 'Bitter'?", "id": "Pahit" },
    { "en": "Kata Baku Dari 'Bizarre'?", "id": "Aneh" },
    { "en": "Kata Baku Dari 'Black'?", "id": "Hitam" },
    { "en": "Kata Baku Dari 'Blackberry'?", "id": "Blackberry" },
    { "en": "Kata Baku Dari 'Blackbird'?", "id": "Burung Hitam" },
    { "en": "Kata Baku Dari 'Blackboard'?", "id": "Papan Tulis" },
    { "en": "Kata Baku Dari 'Blackmail'?", "id": "Pemerasan" },
    { "en": "Kata Baku Dari 'Blacksmith'?", "id": "Pandai Besi" },
    { "en": "Kata Baku Dari 'Bladder'?", "id": "Kandung Kemih" },
    { "en": "Kata Baku Dari 'Blade'?", "id": "Bilah" },
    { "en": "Kata Baku Dari 'Blame'?", "id": "Menyalahkan" },
    { "en": "Kata Baku Dari 'Blank'?", "id": "Kosong" },
    { "en": "Kata Baku Dari 'Blanket'?", "id": "Selimut" },
    { "en": "Kata Baku Dari 'Blast'?", "id": "Ledakan" },
    { "en": "Kata Baku Dari 'Blaze'?", "id": "Kobaran Api" },
    { "en": "Kata Baku Dari 'Bleach'?", "id": "Pemutih" },
    { "en": "Kata Baku Dari 'Bleak'?", "id": "Suram" },
    { "en": "Kata Baku Dari 'Bleed'?", "id": "Berdarah" },
    { "en": "Kata Baku Dari 'Blemish'?", "id": "Noda" },
    { "en": "Kata Baku Dari 'Blend'?", "id": "Campuran" },
    { "en": "Kata Baku Dari 'Bless'?", "id": "Memberkati" },
    { "en": "Kata Baku Dari 'Blessing'?", "id": "Berkah" },
    { "en": "Kata Baku Dari 'Blind'?", "id": "Buta" },
    { "en": "Kata Baku Dari 'Blink'?", "id": "Berkedip" },
    { "en": "Kata Baku Dari 'Bliss'?", "id": "Kebahagiaan" },
    { "en": "Kata Baku Dari 'Blister'?", "id": "Lepuh" },
    { "en": "Kata Baku Dari 'Blizzard'?", "id": "Badai Salju" },
    { "en": "Kata Baku Dari 'Bloat'?", "id": "Kembung" },
    { "en": "Kata Baku Dari 'Blonde'?", "id": "Pirang" },
    { "en": "Kata Baku Dari 'Blood'?", "id": "Darah" },
    { "en": "Kata Baku Dari 'Bloom'?", "id": "Mekar" },
    { "en": "Kata Baku Dari 'Blossom'?", "id": "Mekar" },
    { "en": "Kata Baku Dari 'Blot'?", "id": "Noda" },
    { "en": "Kata Baku Dari 'Blouse'?", "id": "Blus" },
    { "en": "Kata Baku Dari 'Blow'?", "id": "Tiupan" },
    { "en": "Kata Baku Dari 'Blue'?", "id": "Biru" },
    { "en": "Kata Baku Dari 'Bluff'?", "id": "Gertakan" },
    { "en": "Kata Baku Dari 'Blunder'?", "id": "Kesalahan" },
    { "en": "Kata Baku Dari 'Blunt'?", "id": "Tumpul" },
    { "en": "Kata Baku Dari 'Blur'?", "id": "Buram" },
    { "en": "Kata Baku Dari 'Blush'?", "id": "Perona Pipi" },
    { "en": "Kata Baku Dari 'Boar'?", "id": "Babi Hutan" },
    { "en": "Kata Baku Dari 'Boast'?", "id": "Membual" },
    { "en": "Kata Baku Dari 'Boat'?", "id": "Perahu" },
    { "en": "Kata Baku Dari 'Body'?", "id": "Tubuh" },
    { "en": "Kata Baku Dari 'Bog'?", "id": "Rawa" },
    { "en": "Kata Baku Dari 'Boil'?", "id": "Bisul" },
    { "en": "Kata Baku Dari 'Bold'?", "id": "Berani" },
    { "en": "Kata Baku Dari 'Bolt'?", "id": "Baut" },
    { "en": "Kata Baku Dari 'Bomb'?", "id": "Bom" },
    { "en": "Kata Baku Dari 'Bomber'?", "id": "Pengebom" },
    { "en": "Kata Baku Dari 'Bond'?", "id": "Ikatan" },
    { "en": "Kata Baku Dari 'Bondage'?", "id": "Perbudakan" },
    { "en": "Kata Baku Dari 'Bone'?", "id": "Tulang" },
    { "en": "Kata Baku Dari 'Bonfire'?", "id": "Api Unggun" },
    { "en": "Kata Baku Dari 'Bonnet'?", "id": "Kap Mobil" },
    { "en": "Kata Baku Dari 'Bonus'?", "id": "Bonus" },
    { "en": "Kata Baku Dari 'Bony'?", "id": "Kurusan" },
    { "en": "Kata Baku Dari 'Book'?", "id": "Buku" },
    { "en": "Kata Baku Dari 'Booklet'?", "id": "Buklet" },
    { "en": "Kata Baku Dari 'Bookmark'?", "id": "Penanda Buku" },
    { "en": "Kata Baku Dari 'Bookshelf'?", "id": "Rak Buku" },
    { "en": "Kata Baku Dari 'Bookstore'?", "id": "Toko Buku" },
    { "en": "Kata Baku Dari 'Boot'?", "id": "Sepatu Bot" },
    { "en": "Kata Baku Dari 'Booth'?", "id": "Bilik" },
    { "en": "Kata Baku Dari 'Bore'?", "id": "Membosankan" },
    { "en": "Kata Baku Dari 'Boredom'?", "id": "Kebosanan" },
    { "en": "Kata Baku Dari 'Born'?", "id": "Lahir" },
    { "en": "Kata Baku Dari 'Borrow'?", "id": "Pinjam" },
    { "en": "Kata Baku Dari 'Boss'?", "id": "Bos" },
    { "en": "Kata Baku Dari 'Botany'?", "id": "Botani" },
    { "en": "Kata Baku Dari 'Both'?", "id": "Keduanya" },
    { "en": "Kata Baku Dari 'Bother'?", "id": "Mengganggu" },
    { "en": "Kata Baku Dari 'Bottle'?", "id": "Botol" },
    { "en": "Kata Baku Dari 'Bottom'?", "id": "Bawah" },
    { "en": "Kata Baku Dari 'Boulder'?", "id": "Batu Besar" }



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
