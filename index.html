import React, { useState, useEffect, useRef } from 'react';
import {
  Activity,
  AlertOctagon,
  AlertTriangle,
  ArrowRight,
  BellRing,
  Check,
  CheckCircle2,
  ChevronDown,
  ChevronUp,
  ClipboardCheck,
  Clock,
  Copy,
  Delete,
  Edit3,
  Globe,
  HeartHandshake,
  Info,
  KeyRound,
  Languages,
  Lock,
  LogOut,
  Megaphone,
  MessageCircleHeart,
  Mic,
  MicOff,
  MonitorPlay,
  PlusCircle,
  Printer,
  QrCode,
  RefreshCw,
  ShieldAlert,
  ShieldCheck,
  Stethoscope,
  Ticket,
  User,
  UserCheck,
  Users,
  Volume2,
  VolumeX,
  X
} from 'lucide-react';

// ============================================================================
// 1. 100% LAYMAN MULTILINGUAL DICTIONARY (BM DEFAULT + EN, ZH, TA, BN, VI)
// Zero medical jargon on patient-facing screens, queue cards, and prompts.
// ============================================================================
const LANGUAGES = {
  BM: {
    code: 'BM',
    name: 'Bahasa Malaysia',
    nativeName: 'Bahasa Malaysia',
    speechLang: 'ms-MY',
    ui: {
      liveBoardTitle: 'Paparan Giliran Semasa',
      clinicBoardLabel: 'Klinik Perubatan',
      edBoardLabel: 'Kecemasan (ED)',
      callingNowLabel: 'Sedang Dipanggil',
      greetingBadge: 'Sistem Giliran & Pra-Temu Janji Mesra Pesakit',
      welcomeHeading: 'Assalamualaikum & Selamat Datang!',
      welcomeSub:
        'Sambil menunggu giliran dipanggil, mari jawab beberapa soalan harian mudah supaya doktor dapat memahami keadaan anda dengan lebih cepat.',
      enterQueueTitle: 'Masukkan Nombor Giliran Anda',
      enterQueueDesc: 'Tekan nombor 4 angka yang tertera pada tiket pendaftaran anda:',
      enterBtn: 'Masuk',
      clearBtn: 'Padam',
      newQrTicketBtn: 'Ambil Tiket Giliran Baru (Simulasi Imbas QR)',
      demoSectionTitle: 'Tiket Contoh Untuk Cuba Sekarang (1-Klik):',
      queueError:
        'Nombor giliran ini tidak dijumpai atau sesi soal selidik telah selesai & dikunci demi privasi. Sila semak tiket anda atau tekan "Ambil Tiket Giliran Baru".',
      privacyAssurance:
        'Privasi anda dilindungi sepenuhnya (PDPA). Tiada pesakit lain boleh melihat nama atau jawapan anda — hanya doktor yang merawat sahaja.',
      fontNormal: 'Biasa',
      fontLarge: 'Besar (A+)',
      fontXLarge: 'Sangat Besar (A++)',
      ttsAutoOn: 'Suara: AKTIF',
      ttsAutoOff: 'Suara: TUTUP',
      listenBtn: 'Dengar Soalan',
      micBtnIdle: 'Cakap Jawapan',
      micBtnListening: 'Sedang Mendengar...',
      yourQueueCardTitle: 'Kad Giliran Anda',
      yourNumberLabel: 'Nombor Anda',
      currentCalledLabel: 'Sedang Dipanggil',
      roomLabel: 'Bilik / Zon',
      peopleAheadZero: 'Giliran anda seterusnya — sila bersedia',
      peopleAheadFmt: (n) => `${n} orang lagi sebelum giliran anda`,
      calledBannerFmt: (q, room) => `Giliran Anda ${q} Sedang Dipanggil ke ${room}!`,
      calledBannerSub: 'Sila masuk ke bilik doktor sekarang. Jawapan anda telah pun dihantar kepada doktor.',
      whoIsAnsweringTitle: 'Sebelum mula, siapa yang menjawab soalan ini?',
      selfOption: 'Saya Pesakit',
      selfDesc: 'Saya sendiri yang akan berjumpa doktor hari ini',
      caregiverOption: 'Saya Wakil / Penjaga',
      caregiverDesc: 'Saya menjawab bagi pihak ibu/bapa, anak atau pasangan',
      startQuestionsBtn: 'Mula Jawab Soalan Mudah',
      stepProgressFmt: (step, total) => `Soalan ${step} daripada ${total} — ambil masa anda`,
      quickTapLabel: 'Pilihan pantas (boleh tekan terus atau taip ayat sendiri di bawah):',
      inputPlaceholder: 'Tulis jawapan dengan bahasa harian biasa di sini...',
      sendBtn: 'Hantar Jawapan',
      finishEarlyBtn: 'Hantar & Lihat Slip Menunggu',
      editPrevBtn: 'Tukar Jawapan Sebelum Ini',
      editWord: 'Tukar',
      saveWord: 'Simpan',
      cancelWord: 'Batal',
      thinkingText: 'Terima kasih, tunggu sekejap ya...',
      painSliderTitle: 'Pilih tahap rasa sakit atau tidak selesa (1 hingga 10):',
      painLevels: [
        { score: 2, label: '1–3 Ringan', desc: 'Sakit ringan sahaja (2/10)', emoji: '🙂', cls: 'bg-emerald-50 border-emerald-300 text-emerald-950' },
        { score: 5, label: '4–6 Sederhana', desc: 'Sakit sederhana, kurang selesa (5/10)', emoji: '😐', cls: 'bg-amber-50 border-amber-300 text-amber-950' },
        { score: 7, label: '7–8 Kuat', desc: 'Sakit kuat, mengganggu aktiviti (7/10)', emoji: '😣', cls: 'bg-orange-50 border-orange-300 text-orange-950' },
        { score: 9, label: '9–10 Sangat Teruk', desc: 'Sangat sakit / hampir tak tertahan (9/10)', emoji: '😫', cls: 'bg-rose-50 border-rose-300 text-rose-950' }
      ],
      waitingSlipBadge: 'Jawapan Telah Dihantar Dengan Selamat Kepada Doktor',
      waitingSlipTitle: 'Slip Menunggu Giliran Anda',
      waitingSlipDesc:
        'Demi privasi anda, semua jawapan kesihatan telah dikunci daripada skrin ini. Sila duduk berehat dan perhatikan nombor giliran anda dipanggil.',
      closeClearKioskBtn: 'Tutup & Kosongkan Skrin (Untuk Pesakit Seterusnya)',
      autoTimeoutFmt: (sec) => `Skrin kiosk akan dikosongkan secara automatik dalam ${sec} saat untuk keselamatan privasi.`,
      emergencyAlertBadge: 'AMARAN KECEMASAN — SILA PANGGIL STAF SEKARANG',
      emergencyHeading: 'Sila Berhenti & Maklumkan Jururawat / Kaunter Segera!',
      emergencyBody:
        'Berdasarkan jawapan anda, doktor atau jururawat perlu memeriksa anda dengan serta-merta. Sila tunjukkan skrin Nombor Giliran ini kepada jururawat atau kaunter sekarang.',
      firstQSelfClinic: 'Boleh cerita sedikit dengan ayat biasa, apakah masalah kesihatan atau rasa tak selesa yang buat anda datang jumpa doktor hari ini?',
      firstQCaregiverClinic: 'Terima kasih kerana menemani beliau. Boleh kongsikan apakah masalah atau rasa tak selesa yang dialami beliau hari ini?',
      firstQSelfED: 'Maaf mendengar anda kurang sihat. Apakah sakit atau masalah paling utama yang anda sedang rasa sekarang?',
      firstQCaregiverED: 'Apakah sakit atau keadaan paling membimbangkan yang sedang berlaku pada beliau sekarang?',
      firstChips: [
        'Demam / batuk / selesema',
        'Sakit perut / pedih ulu hati',
        'Pening kepala / rasa melayang',
        'Sakit dada / susah bernafas',
        'Susulan ubat / pemeriksaan biasa'
      ]
    }
  },
  EN: {
    code: 'EN',
    name: 'English',
    nativeName: 'English',
    speechLang: 'en-US',
    ui: {
      liveBoardTitle: 'Live Queue Display',
      clinicBoardLabel: 'Medical Clinic',
      edBoardLabel: 'Emergency (ED)',
      callingNowLabel: 'Now Calling',
      greetingBadge: 'Patient-Friendly Queue & Pre-Visit Helper',
      welcomeHeading: 'Hello & Welcome!',
      welcomeSub:
        'While waiting for your queue number to be called, let us ask a few simple everyday questions so your doctor can help you faster.',
      enterQueueTitle: 'Enter Your Queue Number',
      enterQueueDesc: 'Tap the 4-digit queue number printed on your hospital registration slip:',
      enterBtn: 'Enter',
      clearBtn: 'Clear',
      newQrTicketBtn: 'Get a New Queue Ticket (Simulate QR Scan)',
      demoSectionTitle: 'Sample Queue Tickets to Try Right Now (1-Tap):',
      queueError:
        'Queue number not found, or your answers have already been securely submitted and locked. Please check your slip or tap "Get a New Queue Ticket".',
      privacyAssurance:
        'Your privacy is strictly protected (PDPA). No other patient can see your name or answers — only your treating doctor.',
      fontNormal: 'Normal',
      fontLarge: 'Large (A+)',
      fontXLarge: 'Extra Large (A++)',
      ttsAutoOn: 'Voice: ON',
      ttsAutoOff: 'Voice: OFF',
      listenBtn: 'Read Aloud',
      micBtnIdle: 'Speak Answer',
      micBtnListening: 'Listening...',
      yourQueueCardTitle: 'Your Waiting Ticket',
      yourNumberLabel: 'Your Number',
      currentCalledLabel: 'Now Calling',
      roomLabel: 'Assigned Room',
      peopleAheadZero: 'You are next — please stand by near your room',
      peopleAheadFmt: (n) => `${n} patient(s) ahead of your turn`,
      calledBannerFmt: (q, room) => `Your Queue Number ${q} Is Being Called to ${room}!`,
      calledBannerSub: 'Please proceed to the consultation room now. Your summary is already with the doctor.',
      whoIsAnsweringTitle: 'Before we begin, who is answering today?',
      selfOption: 'I am the Patient',
      selfDesc: 'I am seeing the doctor for myself today',
      caregiverOption: 'Family / Caregiver',
      caregiverDesc: 'I am answering on behalf of my parent, child, or spouse',
      startQuestionsBtn: 'Start Simple Questions',
      stepProgressFmt: (step, total) => `Question ${step} of ${total} — take your time`,
      quickTapLabel: 'Quick tap choices (or type in your own words below):',
      inputPlaceholder: 'Type your answer in simple everyday words...',
      sendBtn: 'Send Answer',
      finishEarlyBtn: 'Submit & Show Waiting Slip',
      editPrevBtn: 'Change Previous Answer',
      editWord: 'Change',
      saveWord: 'Save',
      cancelWord: 'Cancel',
      thinkingText: 'Thank you, preparing next question...',
      painSliderTitle: 'How strong is the pain or discomfort (1 to 10)?',
      painLevels: [
        { score: 2, label: '1–3 Mild', desc: 'Mild discomfort only (2/10)', emoji: '🙂', cls: 'bg-emerald-50 border-emerald-300 text-emerald-950' },
        { score: 5, label: '4–6 Moderate', desc: 'Moderate discomfort (5/10)', emoji: '😐', cls: 'bg-amber-50 border-amber-300 text-amber-950' },
        { score: 7, label: '7–8 Strong', desc: 'Strong pain, hard to ignore (7/10)', emoji: '😣', cls: 'bg-orange-50 border-orange-300 text-orange-950' },
        { score: 9, label: '9–10 Very Severe', desc: 'Very severe / unbearable pain (9/10)', emoji: '😫', cls: 'bg-rose-50 border-rose-300 text-rose-950' }
      ],
      waitingSlipBadge: 'Answers Safely Sent to Your Doctor',
      waitingSlipTitle: 'Your Queue Waiting Slip',
      waitingSlipDesc:
        'To protect your privacy, your medical answers have been cleared from this screen. Please relax and watch for your queue number.',
      closeClearKioskBtn: 'Close & Clear Screen (For Next Patient)',
      autoTimeoutFmt: (sec) => `Shared kiosk screen will automatically clear in ${sec}s to protect privacy.`,
      emergencyAlertBadge: 'URGENT ALERT — PLEASE INFORM STAFF NOW',
      emergencyHeading: 'Please Stop & Alert a Nurse or Counter Staff Immediately!',
      emergencyBody:
        'Based on what you shared, a nurse or doctor needs to check on you right away. Please show this Queue Number screen to hospital staff immediately.',
      firstQSelfClinic: 'In your own everyday words, what health worry or discomfort brings you to see the doctor today?',
      firstQCaregiverClinic: 'Thank you for accompanying them. Could you share in everyday words what discomfort brings them in today?',
      firstQSelfED: 'I am sorry you are feeling unwell. What is the main pain or problem troubling you right now?',
      firstQCaregiverED: 'What is the main pain or worrying symptom happening to them right now?',
      firstChips: [
        'Fever / cough / flu',
        'Stomach ache / heartburn',
        'Dizziness / headache',
        'Chest pain / short of breath',
        'Medicine refill / routine follow-up'
      ]
    }
  },
  ZH: {
    code: 'ZH',
    name: 'Mandarin',
    nativeName: '中文',
    speechLang: 'zh-CN',
    ui: {
      liveBoardTitle: '实时叫号显示屏',
      clinicBoardLabel: '内科门诊',
      edBoardLabel: '急诊部 (ED)',
      callingNowLabel: '正在叫号',
      greetingBadge: '贴心候诊叫号与诊前小助手',
      welcomeHeading: '您好，欢迎来到医院！',
      welcomeSub: '在等候叫号的同时，我们用日常家常话问您几个简单问题，让医生更快了解您的情况。',
      enterQueueTitle: '请输入您的排队号码',
      enterQueueDesc: '请点击挂号单上的 4 位数排队号码：',
      enterBtn: '进入',
      clearBtn: '清除',
      newQrTicketBtn: '领取新排队号（模拟扫码取号）',
      demoSectionTitle: '一键体验测试排队号：',
      queueError: '找不到此排队号码，或您的回答已安全提交并锁屏。请核对号码单或点击“领取新排队号”。',
      privacyAssurance: '您的个人隐私受严格保护，其他病人无法看到您的名字或回答，只有主治医生可以查看。',
      fontNormal: '标准',
      fontLarge: '大字 (A+)',
      fontXLarge: '特大字 (A++)',
      ttsAutoOn: '语音: 开启',
      ttsAutoOff: '语音: 关闭',
      listenBtn: '听问题',
      micBtnIdle: '语音回答',
      micBtnListening: '正在聆听...',
      yourQueueCardTitle: '您的候诊号码卡',
      yourNumberLabel: '您的号码',
      currentCalledLabel: '当前叫号',
      roomLabel: '诊室 / 区域',
      peopleAheadZero: '马上轮到您了，请准备',
      peopleAheadFmt: (n) => `前面还有 ${n} 位病人在等候`,
      calledBannerFmt: (q, room) => `您的号码 ${q} 正在叫号，请前往 ${room}！`,
      calledBannerSub: '请现在进入诊室，您的回答已发送给医生。',
      whoIsAnsweringTitle: '开始之前，请问是谁在回答问题？',
      selfOption: '我是病人本人',
      selfDesc: '今天是我自己看医生',
      caregiverOption: '我是家属 / 陪同者',
      caregiverDesc: '我帮父母、孩子或配偶代答',
      startQuestionsBtn: '开始回答简单问题',
      stepProgressFmt: (step, total) => `第 ${step} / ${total} 题 — 慢慢来不用急`,
      quickTapLabel: '点击快捷选项（或在下方用家常话输入）：',
      inputPlaceholder: '请用平时说话的方式在这里输入...',
      sendBtn: '发送回答',
      finishEarlyBtn: '提交并查看候诊单',
      editPrevBtn: '修改之前的回答',
      editWord: '修改',
      saveWord: '保存',
      cancelWord: '取消',
      thinkingText: '谢谢您，请稍候...',
      painSliderTitle: '请选择疼痛或不舒服的程度 (1至10)：',
      painLevels: [
        { score: 2, label: '1–3 轻微', desc: '轻微不舒服 (2/10)', emoji: '🙂', cls: 'bg-emerald-50 border-emerald-300 text-emerald-950' },
        { score: 5, label: '4–6 中等', desc: '中等疼痛或难受 (5/10)', emoji: '😐', cls: 'bg-amber-50 border-amber-300 text-amber-950' },
        { score: 7, label: '7–8 很痛', desc: '疼痛明显，很难受 (7/10)', emoji: '😣', cls: 'bg-orange-50 border-orange-300 text-orange-950' },
        { score: 9, label: '9–10 剧烈难忍', desc: '非常痛，几乎受不了 (9/10)', emoji: '😫', cls: 'bg-rose-50 border-rose-300 text-rose-950' }
      ],
      waitingSlipBadge: '回答已安全发送给主治医生',
      waitingSlipTitle: '您的候诊排队单',
      waitingSlipDesc: '为了保护您的隐私，刚才的医疗回答已从屏幕隐藏。请安心坐下留意叫号。',
      closeClearKioskBtn: '关闭并清空屏幕（供下一位病人使用）',
      autoTimeoutFmt: (sec) => `公共屏幕将在 ${sec} 秒后自动清空以保护隐私。`,
      emergencyAlertBadge: '紧急提示 — 请立即通知医护人员',
      emergencyHeading: '请停止答题，并马上通知护士或柜台人员！',
      emergencyBody: '根据您刚才描述的情况，医护人员需要立即为您检查。请马上把此排队号码屏幕拿给护士看。',
      firstQSelfClinic: '请用平时的家常话说说，今天主要是哪里不舒服来看医生？',
      firstQCaregiverClinic: '辛苦您陪家人来看诊。可以说说他/她今天主要是哪里不舒服吗？',
      firstQSelfED: '辛苦您了，请问现在最让您难受或疼痛的是什么情况？',
      firstQCaregiverED: '请问他/她现在最严重、最让人担心的是什么症状？',
      firstChips: ['发烧 / 咳嗽 / 感冒', '肚子痛 / 胃痛反酸', '头晕 / 头痛', '胸口闷痛 / 呼吸困难', '定期复诊 / 配长期药']
    }
  },
  TA: {
    code: 'TA',
    name: 'Tamil',
    nativeName: 'தமிழ்',
    speechLang: 'ta-IN',
    ui: {
      liveBoardTitle: 'தற்போதைய வரிசை எண்',
      clinicBoardLabel: 'மருத்துவ கிளினிக்',
      edBoardLabel: 'அவசர சிகிச்சை (ED)',
      callingNowLabel: 'இப்போது அழைக்கப்படுகிறது',
      greetingBadge: 'நோயாளி வரிசை & முன்பதிவு உதவியாளர்',
      welcomeHeading: 'வணக்கம் & நல்வரவு!',
      welcomeSub: 'உங்கள் வரிசை எண்ணுக்காகக் காத்திருக்கும்போது, மருத்துவர் உங்களை விரைவாகப் புரிந்துகொள்ள சில எளிய கேள்விகளுக்குப் பதிலளிக்கலாம்.',
      enterQueueTitle: 'உங்கள் வரிசை எண்ணை உள்ளிடவும்',
      enterQueueDesc: 'உங்கள் பதிவுச் சீட்டில் உள்ள 4 இலக்க வரிசை எண்ணை அழுத்தவும்:',
      enterBtn: 'உள்ளே செல்',
      clearBtn: 'அழி',
      newQrTicketBtn: 'புதிய வரிசை எண் பெறுக (QR மாதிரி)',
      demoSectionTitle: 'உடனடி சோதனைக்கான மாதிரி எண்கள்:',
      queueError: 'வரிசை எண் கிடைக்கவில்லை அல்லது உங்கள் பதில்கள் ஏற்கனவே பாதுகாப்பாகப் பூட்டப்பட்டுள்ளன.',
      privacyAssurance: 'உங்கள் தகவல்கள் பாதுகாப்பானவை. உங்கள் மருத்துவர் மட்டுமே பார்க்க முடியும்.',
      fontNormal: 'சாதாரண',
      fontLarge: 'பெரியது (A+)',
      fontXLarge: 'மிகப்பெரியது (A++)',
      ttsAutoOn: 'குரல்: ஆன்',
      ttsAutoOff: 'குரல்: ஆஃப்',
      listenBtn: 'கேள்வியைக் கேட்க',
      micBtnIdle: 'பேசவும்',
      micBtnListening: 'கேட்கிறது...',
      yourQueueCardTitle: 'உங்கள் வரிசை அட்டை',
      yourNumberLabel: 'உங்கள் எண்',
      currentCalledLabel: 'தற்போதைய எண்',
      roomLabel: 'அறை',
      peopleAheadZero: 'அடுத்தது உங்கள் முறை — தயாராக இருங்கள்',
      peopleAheadFmt: (n) => `உங்களுக்கு முன் ${n} பேர் உள்ளனர்`,
      calledBannerFmt: (q, room) => `உங்கள் எண் ${q} இப்போது ${room}-க்கு அழைக்கப்படுகிறது!`,
      calledBannerSub: 'தயவுசெய்து மருத்துவர் அறைக்குச் செல்லவும்.',
      whoIsAnsweringTitle: 'இன்று யார் பதிலளிக்கிறீர்கள்?',
      selfOption: 'நானே நோயாளி',
      selfDesc: 'நான் எனக்காக மருத்துவரைப் பார்க்க வந்துள்ளேன்',
      caregiverOption: 'குடும்பத்தினர் / உதவியாளர்',
      caregiverDesc: 'நான் என் உறவினருக்காகப் பதிலளிக்கிறேன்',
      startQuestionsBtn: 'எளிய கேள்விகளைத் தொடங்கு',
      stepProgressFmt: (step, total) => `கேள்வி ${step} / ${total} — பொறுமையாகப் பதிலளிக்கவும்`,
      quickTapLabel: 'எளிய தேர்வுகள் (அல்லது கீழே தட்டச்சு செய்யவும்):',
      inputPlaceholder: 'உங்கள் சாதாரண வார்த்தைகளில் எழுதவும்...',
      sendBtn: 'பதிலை அனுப்பு',
      finishEarlyBtn: 'முடித்து காத்திருப்புச் சீட்டைப் பார்',
      editPrevBtn: 'முந்தைய பதிலை மாற்ற',
      editWord: 'மாற்று',
      saveWord: 'சேமி',
      cancelWord: 'ரத்து',
      thinkingText: 'நன்றி, சற்று காத்திருக்கவும்...',
      painSliderTitle: 'வலியின் அளவு எவ்வளவு (1 முதல் 10)?',
      painLevels: [
        { score: 2, label: '1–3 இலேசானது', desc: 'இலேசான வலி (2/10)', emoji: '🙂', cls: 'bg-emerald-50 border-emerald-300 text-emerald-950' },
        { score: 5, label: '4–6 மிதமானது', desc: 'மிதமான வலி (5/10)', emoji: '😐', cls: 'bg-amber-50 border-amber-300 text-amber-950' },
        { score: 7, label: '7–8 அதிக வலி', desc: 'அதிக வலி (7/10)', emoji: '😣', cls: 'bg-orange-50 border-orange-300 text-orange-950' },
        { score: 9, label: '9–10 தாங்க முடியாதது', desc: 'மிகக் கடுமையான வலி (9/10)', emoji: '😫', cls: 'bg-rose-50 border-rose-300 text-rose-950' }
      ],
      waitingSlipBadge: 'பதில்கள் மருத்துவருக்குப் பாதுகாப்பாக அனுப்பப்பட்டன',
      waitingSlipTitle: 'உங்கள் காத்திருப்பு வரிசைச் சீட்டு',
      waitingSlipDesc: 'உங்கள் ரகசியம் காக்க பதில்கள் திரையிலிருந்து மறைக்கப்பட்டுள்ளன. உங்கள் எண் அழைக்கப்படும் வரை காத்திருக்கவும்.',
      closeClearKioskBtn: 'திரையை மூடி அழிக்கவும் (அடுத்த நோயாளிக்கு)',
      autoTimeoutFmt: (sec) => `பாதுகாப்புக்காக திரை ${sec} வினாடிகளில் தானாக மூடப்படும்.`,
      emergencyAlertBadge: 'அவசர எச்சரிக்கை — உடனே செவிலியரை அழைக்கவும்',
      emergencyHeading: 'உடனடியாக செவிலியர் அல்லது கவுண்டர் ஊழியரிடம் தெரிவிக்கவும்!',
      emergencyBody: 'உங்களை உடனடியாக மருத்துவர் பரிசோதிக்க வேண்டும். இந்த வரிசை எண் திரையை உடனே செவிலியரிடம் காட்டவும்.',
      firstQSelfClinic: 'இன்று என்ன உடல்நலக் குறைவு அல்லது வலிக்காக மருத்துவரைப் பார்க்க வந்துள்ளீர்கள்?',
      firstQCaregiverClinic: 'இன்று என்ன சிரமத்திற்காக இவரை மருத்துவரிடம் அழைத்து வந்துள்ளீர்கள்?',
      firstQSelfED: 'இப்போது உங்களுக்கு இருக்கும் மிக முக்கியமான வலி அல்லது சிரமம் என்ன?',
      firstQCaregiverED: 'இப்போது இவருக்கு இருக்கும் மிக முக்கியமான சிரமம் என்ன?',
      firstChips: ['காய்ச்சல் / இருமல்', 'வயிற்று வலி / நெஞ்செரிச்சல்', 'தலைச்சுற்றல் / தலைவலி', 'நெஞ்சு வலி / மூச்சுத் திணறல்', 'வழக்கமான பரிசோதனை / மருந்து']
    }
  },
  BN: {
    code: 'BN',
    name: 'Bengali',
    nativeName: 'বাংলা',
    speechLang: 'bn-BD',
    ui: {
      liveBoardTitle: 'বর্তমান সিরিয়াল নম্বর বোর্ড',
      clinicBoardLabel: 'মেডিকেল ক্লিনিক',
      edBoardLabel: 'জরুরি বিভাগ (ED)',
      callingNowLabel: 'এখন ডাকা হচ্ছে',
      greetingBadge: 'রোগীবান্ধব সিরিয়াল ও প্রাক-পরামর্শ সহায়ক',
      welcomeHeading: 'আসসালামু আলাইকুম ও স্বাগতম!',
      welcomeSub: 'আপনার সিরিয়াল নম্বরের জন্য অপেক্ষা করার সময় সহজ ভাষায় কয়েকটি প্রশ্নের উত্তর দিন, যাতে ডাক্তার দ্রুত আপনার সমস্যা বুঝতে পারেন।',
      enterQueueTitle: 'আপনার সিরিয়াল নম্বর লিখুন',
      enterQueueDesc: 'আপনার টিকিটের ৪ সংখ্যার সিরিয়াল নম্বরটি চাপুন:',
      enterBtn: 'প্রবেশ করুন',
      clearBtn: 'মুছুন',
      newQrTicketBtn: 'নতুন সিরিয়াল টিকিট নিন (QR সিমুলেশন)',
      demoSectionTitle: 'পরীক্ষা করার জন্য নমুনা টিকিট:',
      queueError: 'সিরিয়াল নম্বর পাওয়া যায়নি অথবা আপনার উত্তর ইতিমধ্যে সুরক্ষিতভাবে লক করা হয়েছে।',
      privacyAssurance: 'আপনার গোপনীয়তা সম্পূর্ণ সুরক্ষিত। অন্য কোনো রোগী আপনার তথ্য দেখতে পাবে না।',
      fontNormal: 'সাধারণ',
      fontLarge: 'বড় (A+)',
      fontXLarge: 'খুব বড় (A++)',
      ttsAutoOn: 'কণ্ঠ: চালু',
      ttsAutoOff: 'কণ্ঠ: বন্ধ',
      listenBtn: 'প্রশ্ন শুনুন',
      micBtnIdle: 'কথা বলুন',
      micBtnListening: 'শুনছি...',
      yourQueueCardTitle: 'আপনার সিরিয়াল কার্ড',
      yourNumberLabel: 'আপনার নম্বর',
      currentCalledLabel: 'এখন চলছে',
      roomLabel: 'কক্ষ / জোন',
      peopleAheadZero: 'এরপরেই আপনার পালা — প্রস্তুত থাকুন',
      peopleAheadFmt: (n) => `আপনার আগে আরও ${n} জন অপেক্ষা করছেন`,
      calledBannerFmt: (q, room) => `আপনার সিরিয়াল ${q} এখন ${room}-এ ডাকা হচ্ছে!`,
      calledBannerSub: 'অনুগ্রহ করে এখন ডাক্তারের কক্ষে প্রবেশ করুন।',
      whoIsAnsweringTitle: 'আজ কে উত্তর দিচ্ছেন?',
      selfOption: 'আমি নিজেই রোগী',
      selfDesc: 'আমি নিজের জন্য ডাক্তার দেখাতে এসেছি',
      caregiverOption: 'পরিবারের সদস্য / অভিভাবক',
      caregiverDesc: 'আমি রোগীর হয়ে উত্তর দিচ্ছি',
      startQuestionsBtn: 'সহজ প্রশ্ন শুরু করুন',
      stepProgressFmt: (step, total) => `প্রশ্ন ${step} / ${total} — ধীরে সুস্থে উত্তর দিন`,
      quickTapLabel: 'সহজ অপশন (অথবা নিচে নিজের ভাষায় লিখুন):',
      inputPlaceholder: 'এখানে সহজ ভাষায় আপনার উত্তর লিখুন...',
      sendBtn: 'উত্তর পাঠান',
      finishEarlyBtn: 'জমা দিন ও ওয়েটিং স্লিপ দেখুন',
      editPrevBtn: 'আগের উত্তর পরিবর্তন করুন',
      editWord: 'বদলান',
      saveWord: 'সংরক্ষণ',
      cancelWord: 'বাতিল',
      thinkingText: 'ধন্যবাদ, একটু অপেক্ষা করুন...',
      painSliderTitle: 'ব্যথা বা কষ্টের মাত্রা কতটুকু (১ থেকে ১০)?',
      painLevels: [
        { score: 2, label: '১–৩ হালকা', desc: 'হালকা ব্যথা (2/10)', emoji: '🙂', cls: 'bg-emerald-50 border-emerald-300 text-emerald-950' },
        { score: 5, label: '৪–৬ মাঝারি', desc: 'মাঝারি ব্যথা (5/10)', emoji: '😐', cls: 'bg-amber-50 border-amber-300 text-amber-950' },
        { score: 7, label: '৭–৮ বেশি', desc: 'তীব্র ব্যথা (7/10)', emoji: '😣', cls: 'bg-orange-50 border-orange-300 text-orange-950' },
        { score: 9, label: '৯–১০ প্রচণ্ড', desc: 'অসহ্য তীব্র ব্যথা (9/10)', emoji: '😫', cls: 'bg-rose-50 border-rose-300 text-rose-950' }
      ],
      waitingSlipBadge: 'উত্তর নিরাপদে ডাক্তারের কাছে পাঠানো হয়েছে',
      waitingSlipTitle: 'আপনার অপেক্ষমাণ সিরিয়াল স্লিপ',
      waitingSlipDesc: 'গোপনীয়তা রক্ষার জন্য আপনার চিকিৎসা তথ্য এই স্ক্রিন থেকে লুকানো হয়েছে। আপনার সিরিয়াল ডাকার জন্য অপেক্ষা করুন।',
      closeClearKioskBtn: 'স্ক্রিন বন্ধ ও পরিষ্কার করুন (পরবর্তী রোগীর জন্য)',
      autoTimeoutFmt: (sec) => `নিরাপত্তার জন্য স্ক্রিনটি ${sec} সেকেন্ডে স্বয়ংক্রিয়ভাবে পরিষ্কার হবে।`,
      emergencyAlertBadge: 'জরুরি সতর্কতা — এখনই নার্সকে জানান',
      emergencyHeading: 'অনুগ্রহ করে থামুন এবং এখনই নার্স বা কাউন্টারে জানান!',
      emergencyBody: 'আপনাকে এখনই ডাক্তার বা নার্সের পরীক্ষা করা প্রয়োজন। এই সিরিয়াল নম্বর স্ক্রিনটি এখনই স্টাফদের দেখান।',
      firstQSelfClinic: 'আজ কোন শারীরিক কষ্ট বা সমস্যার জন্য ডাক্তার দেখাতে এসেছেন, সহজ কথায় বলবেন?',
      firstQCaregiverClinic: 'আজ কী সমস্যার কারণে ওনাকে ডাক্তারের কাছে নিয়ে এসেছেন?',
      firstQSelfED: 'এই মুহূর্তে আপনার সবচেয়ে বেশি কী কষ্ট বা ব্যথা হচ্ছে?',
      firstQCaregiverED: 'এই মুহূর্তে ওনার সবচেয়ে গুরুতর সমস্যা কী হচ্ছে?',
      firstChips: ['জ্বর / কাশি / সর্দি', 'পেটে ব্যথা / গ্যাস্ট্রিক', 'মাথা ঘোরা / মাথাব্যথা', 'বুকে ব্যথা / শ্বাসকষ্ট', 'নিয়মিত চেক-আপ / ওষুধ']
    }
  },
  VI: {
    code: 'VI',
    name: 'Vietnamese',
    nativeName: 'Tiếng Việt',
    speechLang: 'vi-VN',
    ui: {
      liveBoardTitle: 'Bảng Số Thứ Tự Trực Tiếp',
      clinicBoardLabel: 'Phòng Khám Nội',
      edBoardLabel: 'Cấp Cứu (ED)',
      callingNowLabel: 'Đang Gọi Số',
      greetingBadge: 'Hệ Thống Số Thứ Tự & Trợ Lý Trước Khám',
      welcomeHeading: 'Xin chào & Chào mừng bạn!',
      welcomeSub: 'Trong lúc chờ gọi số thứ tự, mời bạn trả lời vài câu hỏi đơn giản hằng ngày để bác sĩ nắm rõ tình trạng của bạn nhanh hơn.',
      enterQueueTitle: 'Nhập Số Thứ Tự Của Bạn',
      enterQueueDesc: 'Nhấn 4 chữ số thứ tự in trên phiếu đăng ký khám của bạn:',
      enterBtn: 'Vào',
      clearBtn: 'Xóa',
      newQrTicketBtn: 'Lấy Số Thứ Tự Mới (Mô Phỏng Quét QR)',
      demoSectionTitle: 'Phiếu Số Thứ Tự Mẫu Để Thử Ngay (1-Chạm):',
      queueError: 'Không tìm thấy số thứ tự hoặc thông tin đã được gửi và khóa bảo mật.',
      privacyAssurance: 'Quyền riêng tư của bạn được bảo mật tuyệt đối. Không bệnh nhân nào khác xem được câu trả lời của bạn.',
      fontNormal: 'Thường',
      fontLarge: 'Chữ Lớn (A+)',
      fontXLarge: 'Rất Lớn (A++)',
      ttsAutoOn: 'Giọng đọc: BẬT',
      ttsAutoOff: 'Giọng đọc: TẮT',
      listenBtn: 'Nghe Câu Hỏi',
      micBtnIdle: 'Nói Câu Trả Lời',
      micBtnListening: 'Đang nghe...',
      yourQueueCardTitle: 'Thẻ Số Thứ Tự Của Bạn',
      yourNumberLabel: 'Số Của Bạn',
      currentCalledLabel: 'Đang Gọi Số',
      roomLabel: 'Phòng Khám',
      peopleAheadZero: 'Sắp đến lượt bạn — vui lòng chuẩn bị',
      peopleAheadFmt: (n) => `Còn ${n} người nữa trước lượt của bạn`,
      calledBannerFmt: (q, room) => `Số Thứ Tự ${q} Của Bạn Đang Được Gọi Vào ${room}!`,
      calledBannerSub: 'Xin mời bạn vào phòng gặp bác sĩ ngay. Thông tin đã được gửi tới bác sĩ.',
      whoIsAnsweringTitle: 'Trước khi bắt đầu, hôm nay ai là người trả lời?',
      selfOption: 'Tôi Là Người Bệnh',
      selfDesc: 'Hôm nay tôi đi khám cho chính mình',
      caregiverOption: 'Người Nhà / Chăm Sóc',
      caregiverDesc: 'Tôi trả lời giúp bố mẹ, con hoặc người thân',
      startQuestionsBtn: 'Bắt Đầu Câu Hỏi Đơn Giản',
      stepProgressFmt: (step, total) => `Câu hỏi ${step} / ${total} — bạn cứ thong thả`,
      quickTapLabel: 'Chọn nhanh bên dưới (hoặc tự gõ bằng lời hằng ngày):',
      inputPlaceholder: 'Nhập câu trả lời bình thường của bạn tại đây...',
      sendBtn: 'Gửi Câu Trả Lời',
      finishEarlyBtn: 'Gửi & Xem Phiếu Chờ Khám',
      editPrevBtn: 'Sửa Câu Trả Lời Trước',
      editWord: 'Sửa',
      saveWord: 'Lưu',
      cancelWord: 'Hủy',
      thinkingText: 'Cảm ơn bạn, vui lòng đợi một chút...',
      painSliderTitle: 'Mức độ đau hoặc khó chịu từ 1 đến 10:',
      painLevels: [
        { score: 2, label: '1–3 Nhẹ', desc: 'Chỉ hơi khó chịu nhẹ (2/10)', emoji: '🙂', cls: 'bg-emerald-50 border-emerald-300 text-emerald-950' },
        { score: 5, label: '4–6 Vừa phải', desc: 'Đau vừa phải (5/10)', emoji: '😐', cls: 'bg-amber-50 border-amber-300 text-amber-950' },
        { score: 7, label: '7–8 Đau nhiều', desc: 'Đau nhiều, khó chịu rõ (7/10)', emoji: '😣', cls: 'bg-orange-50 border-orange-300 text-orange-950' },
        { score: 9, label: '9–10 Rất dữ dội', desc: 'Đau dữ dội khó chịu nổi (9/10)', emoji: '😫', cls: 'bg-rose-50 border-rose-300 text-rose-950' }
      ],
      waitingSlipBadge: 'Đã Gửi An Toàn Cho Bác Sĩ',
      waitingSlipTitle: 'Phiếu Chờ Gọi Số Của Bạn',
      waitingSlipDesc: 'Để bảo mật riêng tư, câu trả lời sức khỏe đã được ẩn khỏi màn hình này. Mời bạn ngồi nghỉ chờ gọi số.',
      closeClearKioskBtn: 'Đóng & Xóa Màn Hình (Cho Bệnh Nhân Tiếp Theo)',
      autoTimeoutFmt: (sec) => `Màn hình dùng chung sẽ tự động xóa sau ${sec} giây để bảo mật.`,
      emergencyAlertBadge: 'CẢNH BÁO KHẨN — BÁO NGAY CHO ĐIỀU DƯỠNG',
      emergencyHeading: 'Vui Lòng Dừng Lại & Báo Ngay Cho Điều Dưỡng / Quầy!',
      emergencyBody: 'Bác sĩ hoặc điều dưỡng cần kiểm tra cho bạn ngay lập tức. Hãy đưa màn hình Số Thứ Tự này cho nhân viên y tế ngay.',
      firstQSelfClinic: 'Bạn có thể kể bằng lời hằng ngày hôm nay bạn thấy khó chịu ở đâu nên đi khám bác sĩ không?',
      firstQCaregiverClinic: 'Cảm ơn bạn đã đi cùng người thân. Hôm nay người thân của bạn có biểu hiện gì nên đi khám?',
      firstQSelfED: 'Hiện tại cơn đau hoặc vấn đề nào làm bạn khó chịu nhất?',
      firstQCaregiverED: 'Hiện tại tình trạng nào của người thân làm bạn lo lắng nhất?',
      firstChips: ['Sốt / ho / cảm cúm', 'Đau bụng / đau dạ dày', 'Chóng mặt / đau đầu', 'Tức ngực / khó thở', 'Tái khám / lấy thuốc định kỳ']
    }
  }
};

// ============================================================================
// 2. DETERMINISTIC MULTILINGUAL RED-FLAG SAFETY INTERCEPTOR
// Runs synchronously BEFORE any AI turn across all 6 languages.
// ============================================================================
const DETERMINISTIC_RED_FLAG_PATTERNS = [
  {
    category: 'High-Risk Chest Pain / Suspected Acute Coronary Syndrome',
    regex:
      /(sakit dada.*kuat|dada.*himpit|dada.*tekan|dada.*ketat.*peluh|sakit dada.*tangan kiri|sakit dada.*rahang|crushing chest|chest.*left arm|chest.*jaw|chest.*sweat|heavy chest pain|胸口剧痛|胸痛.*出汗|胸闷.*左臂|நெஞ்சு வலி.*வியர்வை|বুকে তীব্র ব্যথা|đau ngực dữ dội|tức ngực.*vã mồ hôi)/i,
    reasonEN:
      'Patient described high-risk central chest pain/pressure with radiation or cold sweating. Routine interview halted immediately for urgent nurse/doctor assessment and 12-lead ECG.'
  },
  {
    category: 'Severe Breathlessness / Respiratory Distress',
    regex:
      /(tak boleh bernafas|tak dapat bernafas|susah bernafas sangat|sesak nafas teruk|tercungap|bibir biru|cannot breathe|can't breathe|gasping|struggling to breathe|lips turning blue|喘不过气|无法呼吸|呼吸极度困难|மூச்சு விட முடியவில்லை|শ্বাস নিতে পারছি না|không thở được|khó thở dữ dội)/i,
    reasonEN:
      'Patient reported severe difficulty breathing / gasping requiring immediate oxygenation and airway triage.'
  },
  {
    category: 'Acute Focal Neurological Deficit / Stroke Warning',
    regex:
      /(muka senget|mulut herot|cakap pelat|lemah sebelah badan|kebas sebelah badan|tak boleh angkat tangan|face droop|slurred speech|one side weak|sudden numbness.*side|口角歪斜|半身无力|一侧手脚麻木|说话大舌头|திடீர் பக்கவாதம்|শরীরের একপাশ অবশ|méo miệng|liệt nửa người|yếu một bên người)/i,
    reasonEN:
      'Patient reported sudden facial droop, slurred speech, or unilateral limb weakness/numbness.'
  },
  {
    category: 'Syncope / Blackout / Seizure',
    regex:
      /(pengsan|pitam terus|tidak sedarkan diri|sawan|tarik-tarik|fainted|passed out|blacked out|unconscious|seizure|晕倒|昏迷|抽搐|மயங்கி விழுந்தார்|অজ্ঞান|ngất xỉu|bất tỉnh|co giật)/i,
    reasonEN:
      'Patient reported fainting/loss of consciousness or seizure activity requiring urgent human assessment.'
  },
  {
    category: 'Active GI / Respiratory Haemorrhage (Vomiting or Coughing Blood)',
    regex:
      /(muntah darah|batuk darah|berak darah banyak|pendarahan tak berhenti|vomiting blood|coughing blood|coughing up blood|bleeding heavily|吐血|咳血|大出血|ரத்த வாந்தி|রক্ত বমি|nôn ra máu|ho ra máu|chảy máu không cầm)/i,
    reasonEN:
      'Patient reported vomiting blood, coughing blood, or uncontrolled bleeding.'
  },
  {
    category: 'Acute Self-Harm / Overdose Crisis',
    regex:
      /(nak mati|rasa nak bunuh diri|cederakan diri|overdose ubat|minum racun|want to die|kill myself|end my life|hurt myself|想自杀|不想活了|தற்கொலை|আত্মহত্যা|muốn chết|tự tử)/i,
    reasonEN:
      'Patient expressed acute self-harm thoughts or overdose requiring immediate compassionate clinical protection.'
  }
];

function checkDeterministicRedFlag(text) {
  if (!text) return null;
  for (const rule of DETERMINISTIC_RED_FLAG_PATTERNS) {
    if (rule.regex.test(text)) {
      return {
        isRedFlag: true,
        category: rule.category,
        reasonEN: rule.reasonEN
      };
    }
  }
  return null;
}

// ============================================================================
// 3. REALISTIC HOSPITAL QUEUE & SYNTHETIC CLINICAL SESSIONS
// Queue Numbers ARE the patient login identifiers (`1022`-`1025`, `9001`-`9002`).
// ============================================================================
const NOT_ASKED_TEXT = 'Not asked / Unassessed — requires doctor verification';

function createBlankClinicalSlots() {
  return {
    presentingComplaint: NOT_ASKED_TEXT,
    hpcDetails: {
      onsetAndDuration: NOT_ASKED_TEXT,
      locationAndCharacter: NOT_ASKED_TEXT,
      severity: NOT_ASKED_TEXT,
      triggersAndRelievers: NOT_ASKED_TEXT
    },
    associatedSymptoms: [],
    positiveFindings: [],
    negativeFindings: [],
    pastMedicalHistory: NOT_ASKED_TEXT,
    pastSurgicalHistory: NOT_ASKED_TEXT,
    medications: NOT_ASKED_TEXT,
    allergies: NOT_ASKED_TEXT,
    familySocialHistory: NOT_ASKED_TEXT,
    patientConcerns: NOT_ASKED_TEXT,
    missingInformation: [
      'Presenting complaint onset, duration & character',
      'Severity & associated symptoms',
      'Past medical & surgical history',
      'Current regular & OTC medications',
      'Drug and food allergies'
    ]
  };
}

const INITIAL_QUEUE_STATE = {
  clinicCurrentNumber: '1022',
  clinicCurrentRoom: 'Bilik Doktor 3',
  edCurrentNumber: '9001',
  edCurrentRoom: 'Zon Saringan Kecemasan',
  nextClinicNumber: 1026,
  nextEdNumber: 9003
};

const INITIAL_SESSIONS = [
  // #9001 — Encik Ahmad (BM ED Red-Flag Chest Pain Escalated)
  {
    id: 'VISIT-ED-9001',
    queueNumber: '9001',
    module: 'ED',
    assignedRoom: 'Zon Saringan Kecemasan',
    patientName: 'Encik Ahmad bin Salleh',
    age: 58,
    sex: 'Male',
    language: 'BM',
    respondentType: 'Self',
    setupCompleted: true,
    medicalLockedOnKiosk: true,
    isCurrentlyCalled: true,
    status: 'URGENT_ESCALATION', // READY_FOR_PATIENT | IN_PROGRESS | COMPLETED | URGENT_ESCALATION | VERIFIED
    createdAt: '01:28 PM',
    previousVisitInfo: 'Medical Clinic (Aug 2026): Hypertension & Dyslipidaemia.',
    redFlag: {
      triggered: true,
      timestamp: '01:30:12 PM',
      category: 'High-Risk Chest Pain / Suspected Acute Coronary Syndrome',
      reasonEN:
        'Patient reported heavy central chest squeezing pain radiating to left arm with cold sweats for 25 minutes. Interview halted immediately; patient instructed to alert ED triage nurse.',
      triggerQuoteNative:
        'Dada tengah saya rasa ketat macam kena himpit kuat sampai ke tangan kiri dan berpeluh sejuk sejak 25 minit tadi.'
    },
    clinicalSlots: {
      presentingComplaint: 'Acute heavy central chest pressure radiating to left arm for 25 minutes',
      hpcDetails: {
        onsetAndDuration: 'Sudden onset 25 minutes ago, continuous',
        locationAndCharacter: 'Central chest heavy squeezing/pressure radiating to left arm',
        severity: 'Severe (routine interview stopped immediately for emergency safety)',
        triggersAndRelievers: NOT_ASKED_TEXT
      },
      associatedSymptoms: ['Cold sweats (diaphoresis)'],
      positiveFindings: [
        'Heavy central chest pressure (25 mins)',
        'Radiation to left upper limb',
        'Associated cold sweating',
        'Known Hypertension & Dyslipidaemia (from prior clinic record)'
      ],
      negativeFindings: [],
      pastMedicalHistory: 'Known Hypertension & High Cholesterol (per prior visit record — unverified today)',
      pastSurgicalHistory: NOT_ASKED_TEXT,
      medications: NOT_ASKED_TEXT,
      allergies: 'Not asked prior to emergency safety halt — MUST VERIFY BEFORE ADMINISTERING DRUGS',
      familySocialHistory: NOT_ASKED_TEXT,
      patientConcerns: 'Urgent relief of chest tightness',
      missingInformation: [
        'Drug and food allergies (stopped early due to red-flag chest pain)',
        'Current daily medications & last dose timing',
        'Immediate 12-lead ECG & vital signs assessment'
      ]
    },
    transcript: [
      {
        id: 'a1',
        sender: 'ai',
        textNative: LANGUAGES.BM.ui.firstQSelfED,
        textEN: 'What is the main pain or problem troubling you right now?',
        timestamp: '01:29:30 PM'
      },
      {
        id: 'a2',
        sender: 'patient',
        textNative:
          'Dada tengah saya rasa ketat macam kena himpit kuat sampai ke tangan kiri dan berpeluh sejuk sejak 25 minit tadi.',
        textEN:
          'My central chest feels tight like being heavily crushed down to my left arm and breaking out in cold sweats for the past 25 minutes.',
        timestamp: '01:30:12 PM',
        triggeredRedFlag: true
      }
    ],
    verifiedSections: {},
    doctorNotes: ''
  },

  // #1022 — Madam Tan (Mandarin Caregiver-assisted Medical Clinic — Currently Called to Bilik 3)
  {
    id: 'VISIT-CL-1022',
    queueNumber: '1022',
    module: 'CLINIC',
    assignedRoom: 'Bilik Doktor 3',
    patientName: 'Madam Tan Mei Ling',
    age: 69,
    sex: 'Female',
    language: 'ZH',
    respondentType: 'Caregiver',
    setupCompleted: true,
    medicalLockedOnKiosk: true,
    isCurrentlyCalled: true,
    status: 'COMPLETED',
    createdAt: '01:05 PM',
    previousVisitInfo: 'Medical Clinic (Jun 2026): Type 2 Diabetes & Hypertension.',
    redFlag: { triggered: false },
    clinicalSlots: {
      presentingComplaint: 'Recurrent morning lightheadedness upon standing for 2 weeks (Caregiver-assisted)',
      hpcDetails: {
        onsetAndDuration: 'Started 2 weeks ago; brief 5-minute spells in the morning',
        locationAndCharacter: 'Postural lightheadedness / unsteadiness when getting out of bed (non-vertiginous)',
        severity: 'Moderate (4/10)',
        triggersAndRelievers: 'Triggered by standing up quickly; relieved after sitting down for a few minutes'
      },
      associatedSymptoms: ['Momentary mild blurred vision on standing'],
      positiveFindings: [
        'Postural morning lightheadedness for 2 weeks',
        'Private GP added Amlodipine 5mg 3 weeks ago on top of existing antihypertensive',
        'Known Type 2 Diabetes & Hypertension'
      ],
      negativeFindings: [
        'Denies syncope or falls',
        'Denies chest pain or palpitations',
        'Denies focal limb weakness or slurred speech'
      ],
      pastMedicalHistory: 'Type 2 Diabetes Mellitus (12 years), Hypertension (10 years)',
      pastSurgicalHistory: 'Right cataract surgery (2023)',
      medications: 'Metformin 1g BD, Perindopril 4mg OD, plus newly added Amlodipine 5mg OD (from private GP 3 weeks ago)',
      allergies: 'Allergic to Penicillin (generalised itchy red skin rash)',
      familySocialHistory: 'Retired, lives with daughter, walks with walking stick outdoors, non-smoker.',
      patientConcerns: 'Daughter is worried the extra blood pressure pill is causing low BP and increasing her fall risk.',
      missingInformation: [
        'Supine & standing postural blood pressure measurements',
        'Capillary blood glucose reading today'
      ]
    },
    transcript: [
      {
        id: 't1',
        sender: 'ai',
        textNative: LANGUAGES.ZH.ui.firstQCaregiverClinic,
        textEN: 'Could you share in everyday words what discomfort brings your family member in today?',
        timestamp: '01:06:10 PM'
      },
      {
        id: 't2',
        sender: 'patient',
        textNative: '我是她女儿帮她回答。妈妈这两个星期早上起床站起来时经常觉得头晕，坐一下又好一点。',
        textEN: '[Daughter]: My mother has often felt lightheaded when standing up from bed in the morning for the past 2 weeks; sitting down makes it better.',
        timestamp: '01:07:02 PM'
      },
      {
        id: 't3',
        sender: 'ai',
        textNative: '有没有试过晕倒跌倒、胸口闷痛，或者手脚没力？',
        textEN: 'Has she had any fainting/falls, chest tightness, or arm/leg weakness?',
        timestamp: '01:07:06 PM'
      },
      {
        id: 't4',
        sender: 'patient',
        textNative: '没有晕倒也没有跌倒，没有胸痛，手脚说话都正常。',
        textEN: 'No fainting or falls, no chest pain, limb strength and speech are normal.',
        timestamp: '01:07:48 PM'
      },
      {
        id: 't5',
        sender: 'ai',
        textNative: '妈妈平时在吃什么长期药？最近有没有加新药？对什么药物或食物会敏感吗？',
        textEN: 'What daily medicines does she take? Any newly added medicines recently? Any drug or food allergies?',
        timestamp: '01:07:52 PM'
      },
      {
        id: 't6',
        sender: 'patient',
        textNative: '她有糖尿病和高血压，吃着 Metformin 和 Perindopril。三个星期前外面诊所多加了一粒血压药 Amlodipine 5mg。她对 Penicillin 敏感会出红疹。我们担心是不是血压药太强让她头晕。',
        textEN: 'She has diabetes and hypertension on Metformin and Perindopril. Three weeks ago an outside GP added Amlodipine 5mg. Allergic to Penicillin (red rash). We worry the BP medication is too strong.',
        timestamp: '01:09:00 PM'
      }
    ],
    verifiedSections: {},
    doctorNotes: ''
  },

  // #1023 — Mr. Rajesh (Tamil Medical Clinic — Completed & Waiting, 1 ahead)
  {
    id: 'VISIT-CL-1023',
    queueNumber: '1023',
    module: 'CLINIC',
    assignedRoom: 'Bilik Doktor 3',
    patientName: 'Mr. Rajesh a/l Krishnan',
    age: 47,
    sex: 'Male',
    language: 'TA',
    respondentType: 'Self',
    setupCompleted: true,
    medicalLockedOnKiosk: true,
    isCurrentlyCalled: false,
    status: 'COMPLETED',
    createdAt: '01:18 PM',
    previousVisitInfo: 'Medical Clinic (Feb 2026): Mild dyspepsia.',
    redFlag: { triggered: false },
    clinicalSlots: {
      presentingComplaint: 'Burning upper abdominal discomfort and post-meal bloating for 6 days',
      hpcDetails: {
        onsetAndDuration: '6 days duration, episodic burning lasting 1–2 hours',
        locationAndCharacter: 'Epigastric burning sensation with fullness after meals',
        severity: 'Moderate (5/10)',
        triggersAndRelievers: 'Aggravated by spicy food and delayed lunch; partial relief with warm water'
      },
      associatedSymptoms: ['Frequent belching', 'Mild nausea without vomiting'],
      positiveFindings: [
        'Epigastric burning pain for 6 days (5/10)',
        'Took OTC painkiller (Diclofenac) for 3 days last week for back strain'
      ],
      negativeFindings: [
        'Denies vomiting or haematemesis',
        'Denies black tarry stools (melena)',
        'Denies chest pain or fever'
      ],
      pastMedicalHistory: 'Previous mild gastritis; no diabetes or hypertension',
      pastSurgicalHistory: 'None',
      medications: 'No chronic medications; took pharmacy Diclofenac tablets for 3 days last week',
      allergies: 'No known drug or food allergies (NKDA)',
      familySocialHistory: 'Office supervisor, non-smoker, drinks coffee twice daily',
      patientConcerns: 'Wants to know if the back painkiller caused stomach irritation and needs medicine for relief.',
      missingInformation: [
        'Abdominal examination for epigastric tenderness',
        'Vital signs verification'
      ]
    },
    transcript: [
      {
        id: 'rj1',
        sender: 'ai',
        textNative: LANGUAGES.TA.ui.firstQSelfClinic,
        textEN: 'What health discomfort brings you to see the doctor today?',
        timestamp: '01:19:10 PM'
      },
      {
        id: 'rj2',
        sender: 'patient',
        textNative: 'கடந்த 6 நாட்களாக மேல் வயிற்றில் எரிச்சலும் சாப்பிட்ட பிறகு வயிறு உப்புசமாகவும் உள்ளது.',
        textEN: 'For the past 6 days I have had upper stomach burning and bloating after eating.',
        timestamp: '01:20:05 PM'
      },
      {
        id: 'rj3',
        sender: 'ai',
        textNative: 'வாந்தி, காய்ச்சல் அல்லது மலம் கருப்பு நிறத்தில் போவது போன்ற அறிகுறிகள் உள்ளதா? சமீபத்தில் வலி மாத்திரை ஏதேனும் எடுத்தீர்களா?',
        textEN: 'Any vomiting, fever, or black stools? Did you take any painkillers recently?',
        timestamp: '01:20:12 PM'
      },
      {
        id: 'rj4',
        sender: 'patient',
        textNative: 'வாந்தி அல்லது காய்ச்சல் இல்லை, மலம் சாதாரணமாக உள்ளது. கடந்த வாரம் முதுகு வலிக்காக பார்மசியில் Diclofenac மாத்திரை 3 நாள் சாப்பிட்டேன். மருந்து அலர்ஜி எதுவும் இல்லை.',
        textEN: 'No vomiting or fever, stools are normal. Last week I took Diclofenac from a pharmacy for 3 days for back pain. No drug allergies.',
        timestamp: '01:21:30 PM'
      }
    ],
    verifiedSections: {},
    doctorNotes: ''
  },

  // #1024 — Puan Siti (Klinik Perubatan — READY FOR LIVE PATIENT TESTING!)
  {
    id: 'VISIT-CL-1024',
    queueNumber: '1024',
    module: 'CLINIC',
    assignedRoom: 'Bilik Doktor 3',
    patientName: 'Puan Siti Aminah binti Othman',
    age: 52,
    sex: 'Female',
    language: 'BM',
    respondentType: 'Self',
    setupCompleted: false,
    medicalLockedOnKiosk: false,
    isCurrentlyCalled: false,
    status: 'READY_FOR_PATIENT',
    createdAt: '01:36 PM',
    previousVisitInfo: 'Klinik Perubatan (Mei 2026): Darah tinggi terkawal (Amlodipine 5mg).',
    redFlag: { triggered: false },
    clinicalSlots: createBlankClinicalSlots(),
    transcript: [],
    verifiedSections: {},
    doctorNotes: ''
  },

  // #9002 — Encik Razak (Jabatan Kecemasan / ED — READY FOR LIVE PATIENT TESTING!)
  {
    id: 'VISIT-ED-9002',
    queueNumber: '9002',
    module: 'ED',
    assignedRoom: 'Zon Saringan Kecemasan',
    patientName: 'Encik Razak bin Mahmud',
    age: 44,
    sex: 'Male',
    language: 'BM',
    respondentType: 'Self',
    setupCompleted: false,
    medicalLockedOnKiosk: false,
    isCurrentlyCalled: false,
    status: 'READY_FOR_PATIENT',
    createdAt: '01:40 PM',
    previousVisitInfo: 'Tiada rekod kemasukan terdahulu.',
    redFlag: { triggered: false },
    clinicalSlots: createBlankClinicalSlots(),
    transcript: [],
    verifiedSections: {},
    doctorNotes: ''
  },

  // #1025 — Walk-in Clinic Ticket #1025 (READY FOR LIVE TESTING)
  {
    id: 'VISIT-CL-1025',
    queueNumber: '1025',
    module: 'CLINIC',
    assignedRoom: 'Bilik Doktor 3',
    patientName: 'Cik Nurul Huda binti Zainal',
    age: 29,
    sex: 'Female',
    language: 'BM',
    respondentType: 'Self',
    setupCompleted: false,
    medicalLockedOnKiosk: false,
    isCurrentlyCalled: false,
    status: 'READY_FOR_PATIENT',
    createdAt: '01:44 PM',
    previousVisitInfo: 'Tiada rekod klinik terdahulu.',
    redFlag: { triggered: false },
    clinicalSlots: createBlankClinicalSlots(),
    transcript: [],
    verifiedSections: {},
    doctorNotes: ''
  }
];

// ============================================================================
// 4. ADAPTIVE CLINICAL INTERVIEW ENGINE (GEMINI 2.5 FLASH + DETERMINISTIC FALLBACK)
// Conducts a warm layman interview in 6 languages while populating structured
// English clinical slots strictly without hallucination.
// ============================================================================
const GEMINI_RESPONSE_SCHEMA = {
  type: 'OBJECT',
  properties: {
    englishTranslationOfLatestAnswer: { type: 'STRING' },
    isEmergencyRedFlag: { type: 'BOOLEAN' },
    redFlagCategory: { type: 'STRING' },
    redFlagReasonEnglish: { type: 'STRING' },
    isInterviewComplete: { type: 'BOOLEAN' },
    stepProgressNumber: { type: 'INTEGER' },
    showPainScaleHelper: { type: 'BOOLEAN' },
    nextLaymanQuestionTranslated: { type: 'STRING' },
    nextLaymanQuestionEnglish: { type: 'STRING' },
    laymanQuickChoicesTranslated: {
      type: 'ARRAY',
      items: { type: 'STRING' }
    },
    clinicalSlots: {
      type: 'OBJECT',
      properties: {
        presentingComplaint: { type: 'STRING' },
        onsetAndDuration: { type: 'STRING' },
        locationAndCharacter: { type: 'STRING' },
        severity: { type: 'STRING' },
        triggersAndRelievers: { type: 'STRING' },
        associatedSymptoms: { type: 'ARRAY', items: { type: 'STRING' } },
        positiveFindings: { type: 'ARRAY', items: { type: 'STRING' } },
        negativeFindings: { type: 'ARRAY', items: { type: 'STRING' } },
        pastMedicalHistory: { type: 'STRING' },
        pastSurgicalHistory: { type: 'STRING' },
        medications: { type: 'STRING' },
        allergies: { type: 'STRING' },
        familySocialHistory: { type: 'STRING' },
        patientConcerns: { type: 'STRING' },
        missingInformation: { type: 'ARRAY', items: { type: 'STRING' } }
      }
    }
  },
  required: [
    'englishTranslationOfLatestAnswer',
    'isEmergencyRedFlag',
    'isInterviewComplete',
    'stepProgressNumber',
    'showPainScaleHelper',
    'nextLaymanQuestionTranslated',
    'nextLaymanQuestionEnglish',
    'laymanQuickChoicesTranslated',
    'clinicalSlots'
  ]
};

async function callGeminiAdaptiveEngine(payload, retries = 2) {
  const apiKey = ''; // Provided automatically by runtime environment
  const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${apiKey}`;

  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const result = await response.json();
      const rawJson = result?.candidates?.[0]?.content?.parts?.[0]?.text;
      if (!rawJson) throw new Error('Empty response');
      return JSON.parse(rawJson);
    } catch (err) {
      if (attempt === retries) throw err;
      await new Promise((res) => setTimeout(res, Math.pow(2, attempt) * 900));
    }
  }
}

// Resilient Deterministic Clinical State-Machine Fallback (6-Language Support)
function runDeterministicClinicalFallback(session, transcript, langCode) {
  const patientTurns = transcript.filter((t) => t.sender === 'patient');
  const turnCount = patientTurns.length;
  const latestText = patientTurns[turnCount - 1]?.textNative || '';
  const rootComplaint = patientTurns[0]?.textNative?.toLowerCase() || '';
  const isCaregiver = session.respondentType === 'Caregiver';

  const slots = JSON.parse(JSON.stringify(session.clinicalSlots));

  if (turnCount === 1) {
    slots.presentingComplaint = `${latestText} (${isCaregiver ? 'Caregiver-reported' : 'Patient-reported'})`;
    slots.positiveFindings = [...new Set([...slots.positiveFindings, `Chief complaint: ${latestText}`])];
  } else if (turnCount === 2) {
    slots.hpcDetails.onsetAndDuration = latestText;
  } else if (turnCount === 3) {
    slots.hpcDetails.severity = latestText;
    slots.hpcDetails.locationAndCharacter = latestText;
  } else if (turnCount === 4) {
    slots.associatedSymptoms = [latestText];
  } else if (turnCount === 5) {
    slots.medications = latestText;
    slots.pastMedicalHistory = latestText;
  } else if (turnCount === 6) {
    slots.allergies = latestText;
  } else {
    slots.patientConcerns = latestText;
    slots.missingInformation = ['Focused physical examination & vital signs by attending doctor'];
  }

  const isStomach = /(perut|ulu hati|gastrik|muntah|stomach|abdom|肚|胃|வயிற்று|পেটে|bụng|dạ dày)/i.test(rootComplaint);

  const questionBankByLang = {
    BM: [
      {
        q: isCaregiver ? 'Sudah berapa lama masalah ini bermula pada beliau?' : 'Sudah berapa lama anda mula rasa macam ini?',
        en: 'How long ago did this symptom start?',
        pain: false,
        chips: ['Baru mula hari ini', '2 – 3 hari lepas', 'Lebih kurang seminggu', 'Sudah lebih sebulan']
      },
      {
        q: 'Sejauh mana tahap rasa sakit atau tidak selesa itu sekarang?',
        en: 'How strong is the pain or discomfort right now?',
        pain: true,
        chips: ['Datang sekejap-sekejap', 'Berterusan sepanjang hari', 'Makin lama makin kuat']
      },
      {
        q: isStomach
          ? 'Selain sakit perut itu, adakah rasa loya, muntah, cirit-birit, atau kurang selera makan?'
          : 'Selain masalah tadi, ada rasa lain seperti demam, pening, batuk, atau badan rasa lemah?',
        en: 'Are there any other accompanying symptoms?',
        pain: false,
        chips: isStomach
          ? ['Ada rasa loya sedikit', 'Ada cirit-birit', 'Cuma kembung angin sahaja', 'Tiada gejala lain']
          : ['Ada demam / seram sejuk', 'Rasa letih sahaja', 'Tiada masalah lain', 'Tak pasti']
      },
      {
        q: 'Adakah makan apa-apa ubat setiap hari (contohnya darah tinggi, kencing manis) atau ubat beli sendiri di farmasi baru-baru ini?',
        en: 'Are you taking any daily medications or recent pharmacy medicines?',
        pain: false,
        chips: ['Tiada makan ubat harian', 'Ada ubat darah tinggi / kencing manis', 'Ada makan ubat tahan sakit farmasi', 'Tak ingat nama ubat']
      },
      {
        q: 'Penting untuk keselamatan ubat: Adakah sebarang alahan (gatal ruam atau bengkak) terhadap mana-mana ubat atau makanan?',
        en: 'Do you have any drug or food allergies?',
        pain: false,
        chips: ['Tiada sebarang alahan', 'Ada alahan ubat', 'Alahan makanan laut / kacang sahaja', 'Tak pasti']
      },
      {
        q: 'Soalan terakhir — apakah perkara utama yang paling anda risaukan atau ingin tanya kepada doktor sebentar lagi?',
        en: 'Last question — what is your main worry or expectation for the doctor today?',
        pain: false,
        chips: ['Nak tahu punca masalah ini', 'Harap dapat ubat untuk cepat lega', 'Nak sambung bekalan ubat', 'Tiada tambahan lain']
      }
    ],
    EN: [
      {
        q: isCaregiver ? 'How long ago did this start for them?' : 'How long ago did you start feeling this way?',
        en: 'How long ago did you start feeling this way?',
        pain: false,
        chips: ['Just started today', '2 – 3 days ago', 'About a week ago', 'More than a month']
      },
      {
        q: 'How strong is the pain or discomfort right now?',
        en: 'How strong is the pain or discomfort right now?',
        pain: true,
        chips: ['Comes and goes', 'Constant all day', 'Getting stronger']
      },
      {
        q: 'Along with that, have you noticed any fever, nausea, dizziness, or unusual tiredness?',
        en: 'Have you noticed any other accompanying symptoms?',
        pain: false,
        chips: ['Mild fever or chills', 'Slight nausea', 'No other symptoms at all', 'Not sure']
      },
      {
        q: 'Are you taking any regular daily medicines (like for blood pressure or diabetes) or pharmacy painkillers recently?',
        en: 'Are you taking any daily medicines or recent pharmacy tablets?',
        pain: false,
        chips: ['No regular medicines', 'Yes, blood pressure / diabetes pills', 'Took pharmacy tablets recently', 'Cannot recall medicine names']
      },
      {
        q: 'Have you ever had an allergic reaction (like rash or swelling) to any medicine or food?',
        en: 'Do you have any allergies to medicines or food?',
        pain: false,
        chips: ['No allergies at all', 'Yes, allergic to a medicine', 'Food allergy only', 'Not sure']
      },
      {
        q: 'Final simple question — what worries you most today, or what do you hope the doctor can help with?',
        en: 'What worries you most today or what would you like the doctor to help with?',
        pain: false,
        chips: ['Want to check the cause', 'Need medicine for symptom relief', 'Routine prescription refill', 'Nothing else to add']
      }
    ]
  };

  const bank = questionBankByLang[langCode] || questionBankByLang.EN;
  const idx = turnCount - 1;
  const isComplete = idx >= bank.length;
  const item = bank[Math.min(idx, bank.length - 1)];

  return {
    englishTranslationOfLatestAnswer: latestText,
    isEmergencyRedFlag: false,
    isInterviewComplete: isComplete,
    stepProgressNumber: Math.min(7, turnCount + 1),
    showPainScaleHelper: !isComplete && item.pain,
    nextLaymanQuestionTranslated: isComplete ? '' : item.q,
    nextLaymanQuestionEnglish: isComplete ? 'Interview complete' : item.en,
    laymanQuickChoicesTranslated: isComplete ? [] : item.chips,
    clinicalSlots: {
      presentingComplaint: slots.presentingComplaint,
      onsetAndDuration: slots.hpcDetails.onsetAndDuration,
      locationAndCharacter: slots.hpcDetails.locationAndCharacter,
      severity: slots.hpcDetails.severity,
      triggersAndRelievers: slots.hpcDetails.triggersAndRelievers,
      associatedSymptoms: slots.associatedSymptoms,
      positiveFindings: slots.positiveFindings,
      negativeFindings: slots.negativeFindings,
      pastMedicalHistory: slots.pastMedicalHistory,
      pastSurgicalHistory: slots.pastSurgicalHistory,
      medications: slots.medications,
      allergies: slots.allergies,
      familySocialHistory: slots.familySocialHistory,
      patientConcerns: slots.patientConcerns,
      missingInformation: slots.missingInformation
    }
  };
}

async function processAdaptiveClinicalTurn(session, transcript, langCode) {
  const langMeta = LANGUAGES[langCode] || LANGUAGES.BM;
  const isCaregiver = session.respondentType === 'Caregiver';

  const systemInstruction = `You are MediPre, a gentle, patient-friendly Malaysian hospital pre-consultation assistant talking to ${
    isCaregiver ? 'a family caregiver answering on behalf of the patient' : 'a patient'
  } waiting for Queue #${session.queueNumber} at ${
    session.module === 'ED' ? 'the Emergency Department (ED)' : 'the Outpatient Medical Clinic'
  }.

MANDATORY LAYMAN & CLINICAL SAFETY RULES:
1. Speak ONLY in ${langMeta.name} (${langMeta.nativeName}) using warm, simple everyday layman language ("bahasa harian biasa").
2. ZERO JARGON TO PATIENT: Never use medical jargon like "presenting complaint", "HPC", "dyspnoea", "epigastric", "radiation", "associated symptoms", or "pharmacological". Speak gently like a helpful Malaysian clinic nurse talking to an elderly patient.
3. ONE QUESTION AT A TIME: Ask ONLY ONE short, clear question per turn. Complete the interview in 6 to 7 total questions covering: (1) onset & how long, (2) severity or exact area of discomfort (set showPainScaleHelper=true when asking pain/discomfort intensity), (3) complaint-specific follow-up symptoms & important negatives, (4) daily medications & chronic conditions like high blood pressure/diabetes, (5) drug or food allergies, (6) patient's main worry/expectation today.
4. HELPFUL QUICK CHIPS: Provide 3 or 4 short everyday laymanQuickChoicesTranslated in ${langMeta.name} tailored to your question.
5. EMERGENCY RED-FLAG DETECTION: If the patient mentions crushing/heavy chest pain, chest pain spreading to arm/jaw or with cold sweat, severe trouble breathing, sudden facial droop/slurred speech/one-sided weakness, fainting/blackout, vomiting/coughing blood, or thoughts of self-harm -> immediately set isEmergencyRedFlag=true and explain redFlagReasonEnglish. Never reassure a patient that dangerous symptoms are harmless.
6. STRICT ZERO-HALLUCINATION ENGLISH CLINICAL SLOTS: Map ONLY what the patient actually stated into concise medical English inside clinicalSlots. Any item not yet asked MUST remain "${NOT_ASKED_TEXT}".`;

  const dialogueHistory = transcript
    .map((t, i) => `${i + 1}. [${t.sender === 'ai' ? 'NURSE_HELPER' : isCaregiver ? 'CAREGIVER' : 'PATIENT'}]: ${t.textNative}`)
    .join('\n');

  const payload = {
    contents: [
      {
        parts: [
          {
            text: `PATIENT DIALOGUE SO FAR:\n${dialogueHistory}\n\nPRIOR HOSPITAL VISIT NOTE: ${
              session.previousVisitInfo
            }\n\nCURRENT ENGLISH CLINICAL SLOTS:\n${JSON.stringify(
              session.clinicalSlots
            )}\n\nGenerate the next single warm layman question in ${langMeta.name} and update clinicalSlots in English.`
          }
        ]
      }
    ],
    systemInstruction: { parts: [{ text: systemInstruction }] },
    generationConfig: {
      responseMimeType: 'application/json',
      responseSchema: GEMINI_RESPONSE_SCHEMA
    }
  };

  try {
    return await callGeminiAdaptiveEngine(payload);
  } catch (e) {
    return runDeterministicClinicalFallback(session, transcript, langCode);
  }
}

// ============================================================================
// 5. MAIN MEDIPRE INTEGRATED QUEUE & PRE-CONSULTATION APPLICATION
// ============================================================================
export default function App() {
  // STRICT PORTAL RBAC:
  // 'PATIENT_PORTAL' | 'COUNTER_PORTAL' (PIN 1122) | 'DOCTOR_PORTAL' (ID DR-FARAH, PIN 8899)
  const [activePortal, setActivePortal] = useState('PATIENT_PORTAL');
  const [authenticatedDoctor, setAuthenticatedDoctor] = useState(null);

  // Live Anonymous Hospital Queue State & Session Store
  const [queueBoard, setQueueBoard] = useState(INITIAL_QUEUE_STATE);
  const [sessionsStore, setSessionsStore] = useState(INITIAL_SESSIONS);

  // PDPA 2010 Immutable Security & Queue Audit Trail
  const [pdpaAuditLog, setPdpaAuditLog] = useState([
    {
      time: '01:09:02 PM',
      role: 'PRIVACY_GUARD',
      actor: 'Queue #1022 Session',
      event: 'Pre-consultation completed; medical answers cleared from patient screen, displaying safe Queue Waiting Slip only.'
    },
    {
      time: '01:21:32 PM',
      role: 'PRIVACY_GUARD',
      actor: 'Queue #1023 Session',
      event: 'Pre-consultation completed in Tamil; translated to English Clinical Report for attending doctor.'
    },
    {
      time: '01:30:12 PM',
      role: 'SAFETY_ENGINE',
      actor: 'Queue #9001 (ED)',
      event: 'URGENT RED-FLAG intercepted (High-Risk Chest Pain). Questionnaire halted; top-priority alert pushed to Doctor Dashboard.'
    }
  ]);

  const appendAudit = (role, actor, event) => {
    const now = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
    setPdpaAuditLog((prev) => [{ time: now, role, actor, event }, ...prev]);
  };

  // ==========================================================================
  // PATIENT PORTAL STATE (LOGIN VIA QUEUE NUMBER + LIVE WAITING CARD)
  // ==========================================================================
  const [patientLang, setPatientLang] = useState('BM');
  const [fontScale, setFontScale] = useState('LARGE'); // 'NORMAL' | 'LARGE' | 'XLARGE'
  const [autoTts, setAutoTts] = useState(false);

  // Stages: 'QUEUE_LOGIN' | 'INTERVIEW' | 'WAITING_SLIP_LOCKED' | 'EMERGENCY_STAFF_ALERT'
  const [patientStage, setPatientStage] = useState('QUEUE_LOGIN');
  const [queueInputDigits, setQueueInputDigits] = useState('');
  const [queueLoginError, setQueueLoginError] = useState('');
  const [activeQueueSessionId, setActiveQueueSessionId] = useState(null);
  const [freshGeneratedSlipBanner, setFreshGeneratedSlipBanner] = useState(null);

  // Conversational & Accessibility Controls
  const [patientTextInput, setPatientTextInput] = useState('');
  const [isAiThinking, setIsAiThinking] = useState(false);
  const [quickChoices, setQuickChoices] = useState([]);
  const [showPainScale, setShowPainScale] = useState(false);
  const [stepProgress, setStepProgress] = useState(1);
  const [showEditHistoryDrawer, setShowEditHistoryDrawer] = useState(false);
  const [editingTurnId, setEditingTurnId] = useState(null);
  const [editingTurnText, setEditingTurnText] = useState('');
  const [isListeningMic, setIsListeningMic] = useState(false);
  const [micFallbackMsg, setMicFallbackMsg] = useState('');
  const recognitionRef = useRef(null);

  // Kiosk Auto-Timeout Countdown on Waiting Slip Screen (60s auto-clear for shared kiosks)
  const [kioskTimeoutSec, setKioskTimeoutSec] = useState(60);

  // Staff Login Modal State
  const [showStaffModal, setShowStaffModal] = useState(false);
  const [staffRoleTab, setStaffRoleTab] = useState('DOCTOR'); // 'DOCTOR' | 'COUNTER'
  const [staffIdField, setStaffIdField] = useState('DR-FARAH');
  const [staffPinField, setStaffPinField] = useState('');
  const [staffAuthError, setStaffAuthError] = useState('');

  // Counter Registration Form State
  const [counterForm, setCounterForm] = useState({
    patientName: '',
    age: '',
    sex: 'Female',
    module: 'CLINIC',
    assignedRoom: 'Bilik Doktor 3',
    language: 'BM'
  });
  const [issuedCounterTicket, setIssuedCounterTicket] = useState(null);

  // Doctor Portal Workspace State
  const [selectedDoctorSessionId, setSelectedDoctorSessionId] = useState('VISIT-ED-9001');
  const [doctorModuleFilter, setDoctorModuleFilter] = useState('ALL');
  const [doctorTab, setDoctorTab] = useState('SUMMARY'); // 'SUMMARY' | 'TRANSCRIPT' | 'AUDIT'
  const [toastMsg, setToastMsg] = useState(null);

  const triggerToast = (msg) => {
    setToastMsg(msg);
    setTimeout(() => setToastMsg((prev) => (prev === msg ? null : prev)), 3800);
  };

  const langDict = LANGUAGES[patientLang] || LANGUAGES.BM;

  const activePatientSession = activeQueueSessionId
    ? sessionsStore.find((s) => s.id === activeQueueSessionId)
    : null;

  const updateSessionById = (id, updater) => {
    setSessionsStore((prev) => prev.map((s) => (s.id === id ? updater(s) : s)));
  };

  // Auto-timeout protection on shared kiosk after interview finishes
  useEffect(() => {
    if (activePortal !== 'PATIENT_PORTAL' || patientStage !== 'WAITING_SLIP_LOCKED') return;
    setKioskTimeoutSec(60);
    const timer = setInterval(() => {
      setKioskTimeoutSec((prev) => {
        if (prev <= 1) {
          clearInterval(timer);
          handleCloseAndClearKiosk();
          return 60;
        }
        return prev - 1;
      });
    }, 1000);
    return () => clearInterval(timer);
  }, [activePortal, patientStage]);

  // Dynamic Elderly-Friendly Font Scale
  const textScale = {
    heading:
      fontScale === 'XLARGE'
        ? 'text-3xl sm:text-4xl'
        : fontScale === 'LARGE'
        ? 'text-2xl sm:text-3xl'
        : 'text-xl sm:text-2xl',
    question:
      fontScale === 'XLARGE'
        ? 'text-2xl sm:text-3xl leading-snug'
        : fontScale === 'LARGE'
        ? 'text-xl sm:text-2xl leading-relaxed'
        : 'text-lg sm:text-xl leading-relaxed',
    body:
      fontScale === 'XLARGE'
        ? 'text-xl'
        : fontScale === 'LARGE'
        ? 'text-base sm:text-lg'
        : 'text-sm sm:text-base',
    chip:
      fontScale === 'XLARGE'
        ? 'text-xl px-5 py-4'
        : fontScale === 'LARGE'
        ? 'text-base sm:text-lg px-4 py-3.5'
        : 'text-sm sm:text-base px-4 py-2.5'
  };

  // Web Speech API Read Aloud (TTS)
  const speakText = (text, force = false) => {
    if ((!autoTts && !force) || typeof window === 'undefined' || !window.speechSynthesis || !text) return;
    try {
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      utter.lang = LANGUAGES[patientLang]?.speechLang || 'ms-MY';
      utter.rate = 0.93;
      window.speechSynthesis.speak(utter);
    } catch (e) {}
  };

  // Calculate live waiting metrics for a patient's Queue Card
  const getWaitingMetrics = (sessionObj) => {
    if (!sessionObj) return null;
    const isED = sessionObj.module === 'ED';
    const currentCalledStr = isED ? queueBoard.edCurrentNumber : queueBoard.clinicCurrentNumber;
    const currentCalledNum = parseInt(currentCalledStr, 10) || 0;
    const myNum = parseInt(sessionObj.queueNumber, 10) || 0;
    const ahead = Math.max(0, myNum - currentCalledNum);
    const isMyTurnCalled = sessionObj.isCurrentlyCalled || currentCalledStr === sessionObj.queueNumber;
    return {
      currentCalledStr,
      ahead,
      isMyTurnCalled,
      room: sessionObj.assignedRoom
    };
  };

  // ==========================================================================
  // PATIENT QUEUE NUMBER LOGIN, DEMO 1-TAP & QR TICKET GENERATOR
  // ==========================================================================
  const launchQueueSession = (sessionObj, chosenLanguage) => {
    const langToUse = chosenLanguage || sessionObj.language || patientLang;
    setPatientLang(langToUse);
    setActiveQueueSessionId(sessionObj.id);
    setQueueInputDigits('');
    setQueueLoginError('');

    // If medical answers were already submitted & locked on kiosk, ONLY show safe Waiting Slip (never expose clinical answers!)
    if (sessionObj.medicalLockedOnKiosk && sessionObj.status !== 'URGENT_ESCALATION') {
      setPatientStage('WAITING_SLIP_LOCKED');
      appendAudit(
        'QUEUE_CHECK',
        `Queue #${sessionObj.queueNumber}`,
        'Checked live queue status on locked slip (medical history remains hidden for PDPA privacy).'
      );
      return;
    }

    if (sessionObj.status === 'URGENT_ESCALATION') {
      setPatientStage('EMERGENCY_STAFF_ALERT');
      return;
    }

    // Initialize Question 1 immediately if transcript is empty
    const lObj = LANGUAGES[langToUse] || LANGUAGES.BM;
    if (sessionObj.transcript.length === 0) {
      const isCaregiver = sessionObj.respondentType === 'Caregiver';
      const isED = sessionObj.module === 'ED';
      const firstQ = isED
        ? isCaregiver
          ? lObj.ui.firstQCaregiverED
          : lObj.ui.firstQSelfED
        : isCaregiver
        ? lObj.ui.firstQCaregiverClinic
        : lObj.ui.firstQSelfClinic;

      const nowTime = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
      updateSessionById(sessionObj.id, (s) => ({
        ...s,
        language: langToUse,
        setupCompleted: true,
        status: 'IN_PROGRESS',
        transcript: [
          {
            id: `ai-${Date.now()}`,
            sender: 'ai',
            textNative: firstQ,
            textEN: isED ? LANGUAGES.EN.ui.firstQSelfED : LANGUAGES.EN.ui.firstQSelfClinic,
            timestamp: nowTime
          }
        ]
      }));
      setQuickChoices(lObj.ui.firstChips || []);
      setShowPainScale(false);
      setStepProgress(1);
      speakText(firstQ);
    } else {
      setQuickChoices(lObj.ui.firstChips || []);
    }

    setPatientStage('INTERVIEW');
    appendAudit(
      'QUEUE_LOGIN',
      `Queue #${sessionObj.queueNumber}`,
      `Patient logged into pre-consultation interview using Queue Number #${sessionObj.queueNumber}.`
    );
  };

  const handleQueueNumberSubmit = (explicitNumber) => {
    const code = (typeof explicitNumber === 'string' ? explicitNumber : queueInputDigits).trim();
    if (code.length !== 4) return;

    const found = sessionsStore.find((s) => s.queueNumber === code);
    if (!found) {
      setQueueLoginError(langDict.ui.queueError);
      setQueueInputDigits('');
      return;
    }
    launchQueueSession(found, patientLang);
  };

  const handleKeypadDigit = (digit) => {
    setQueueLoginError('');
    if (queueInputDigits.length < 4) {
      const next = queueInputDigits + digit;
      setQueueInputDigits(next);
    }
  };

  // "Ambil Tiket Giliran Baru (Simulasi QR)" -> Issues next sequential Clinic Queue Number & opens immediately!
  const handleSimulateNewQrQueueTicket = () => {
    const newQNum = String(queueBoard.nextClinicNumber);
    const nowTime = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    const newSession = {
      id: `VISIT-CL-${newQNum}`,
      queueNumber: newQNum,
      module: 'CLINIC',
      assignedRoom: 'Bilik Doktor 3',
      patientName: `Pesakit Walk-In #${newQNum}`,
      age: 40,
      sex: 'Unspecified',
      language: patientLang,
      respondentType: 'Self',
      setupCompleted: true,
      medicalLockedOnKiosk: false,
      isCurrentlyCalled: false,
      status: 'READY_FOR_PATIENT',
      createdAt: nowTime,
      previousVisitInfo: 'Pendaftaran QR Tiket Giliran Baru.',
      redFlag: { triggered: false },
      clinicalSlots: createBlankClinicalSlots(),
      transcript: [],
      verifiedSections: {},
      doctorNotes: ''
    };

    setQueueBoard((prev) => ({ ...prev, nextClinicNumber: prev.nextClinicNumber + 1 }));
    setSessionsStore((prev) => [...prev, newSession]);
    setFreshGeneratedSlipBanner(newQNum);
    appendAudit('QR_TICKET_ISSUED', `Queue #${newQNum}`, 'Issued new sequential Queue Ticket via QR simulation.');
    launchQueueSession(newSession, patientLang);
  };

  // Toggle Respondent Type (`Saya Pesakit` vs `Saya Wakil / Penjaga`) live in Accessibility Toolbar
  const handleToggleRespondent = (newType) => {
    if (!activePatientSession) return;
    const lObj = LANGUAGES[patientLang] || LANGUAGES.BM;
    updateSessionById(activePatientSession.id, (s) => {
      const updatedTranscript = [...s.transcript];
      if (updatedTranscript.length === 1 && updatedTranscript[0].sender === 'ai') {
        const isED = s.module === 'ED';
        updatedTranscript[0] = {
          ...updatedTranscript[0],
          textNative: isED
            ? newType === 'Caregiver'
              ? lObj.ui.firstQCaregiverED
              : lObj.ui.firstQSelfED
            : newType === 'Caregiver'
            ? lObj.ui.firstQCaregiverClinic
            : lObj.ui.firstQSelfClinic
        };
      }
      return { ...s, respondentType: newType, transcript: updatedTranscript };
    });
  };

  // Live Language Switch on Patient Screen
  const handleSelectLanguage = (newLangCode) => {
    setPatientLang(newLangCode);
    if (!activePatientSession) return;
    const lObj = LANGUAGES[newLangCode] || LANGUAGES.BM;
    updateSessionById(activePatientSession.id, (s) => {
      const updatedTranscript = [...s.transcript];
      if (updatedTranscript.length === 1 && updatedTranscript[0].sender === 'ai') {
        const isCaregiver = s.respondentType === 'Caregiver';
        const isED = s.module === 'ED';
        updatedTranscript[0] = {
          ...updatedTranscript[0],
          textNative: isED
            ? isCaregiver
              ? lObj.ui.firstQCaregiverED
              : lObj.ui.firstQSelfED
            : isCaregiver
            ? lObj.ui.firstQCaregiverClinic
            : lObj.ui.firstQSelfClinic
        };
        setQuickChoices(lObj.ui.firstChips || []);
      }
      return { ...s, language: newLangCode, transcript: updatedTranscript };
    });
  };

  // Web Speech API Microphone Input (`Cakap Jawapan`)
  const handleToggleVoiceMic = () => {
    if (typeof window === 'undefined') return;
    const SpeechRec = window.SpeechRecognition || window.webkitSpeechRecognition;
    if (!SpeechRec) {
      setMicFallbackMsg(
        'Pelayar peranti ini tidak menyokong mikrofon suara secara terus. Sila tekan pilihan jawapan pantas atau taip di kotak bawah.'
      );
      return;
    }

    if (isListeningMic && recognitionRef.current) {
      recognitionRef.current.stop();
      setIsListeningMic(false);
      return;
    }

    try {
      setMicFallbackMsg('');
      const rec = new SpeechRec();
      rec.lang = LANGUAGES[patientLang]?.speechLang || 'ms-MY';
      rec.interimResults = false;
      rec.onstart = () => setIsListeningMic(true);
      rec.onresult = (e) => {
        const spoken = e.results?.[0]?.[0]?.transcript || '';
        setPatientTextInput((prev) => (prev ? `${prev} ${spoken}` : spoken));
      };
      rec.onerror = () => {
        setIsListeningMic(false);
        setMicFallbackMsg('Suara kurang jelas — sila cuba bercakap semula atau tekan pilihan jawapan.');
      };
      rec.onend = () => setIsListeningMic(false);
      recognitionRef.current = rec;
      rec.start();
    } catch (err) {
      setIsListeningMic(false);
    }
  };

  // ==========================================================================
  // CORE CONVERSATIONAL TURN HANDLER (RED-FLAG CHECK + GEMINI 2.5 FLASH)
  // ==========================================================================
  const processPatientAnswerTurn = async (sessionObj, nextTranscript, rawAnswerText) => {
    const nowTime = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });

    // 1. Synchronous Multilingual Red-Flag Check FIRST
    const deterministicFlag = checkDeterministicRedFlag(rawAnswerText);
    if (deterministicFlag) {
      updateSessionById(sessionObj.id, (s) => ({
        ...s,
        status: 'URGENT_ESCALATION',
        medicalLockedOnKiosk: true,
        transcript: nextTranscript.map((t, idx) =>
          idx === nextTranscript.length - 1 ? { ...t, triggeredRedFlag: true, textEN: rawAnswerText } : t
        ),
        redFlag: {
          triggered: true,
          timestamp: nowTime,
          category: deterministicFlag.category,
          reasonEN: deterministicFlag.reasonEN,
          triggerQuoteNative: rawAnswerText
        },
        clinicalSlots: {
          ...s.clinicalSlots,
          presentingComplaint:
            s.clinicalSlots.presentingComplaint === NOT_ASKED_TEXT
              ? `URGENT RED-FLAG: ${rawAnswerText}`
              : s.clinicalSlots.presentingComplaint,
          positiveFindings: [
            ...new Set([...s.clinicalSlots.positiveFindings, `Emergency symptom reported: "${rawAnswerText}"`])
          ]
        }
      }));

      appendAudit(
        'SAFETY_ENGINE',
        `Queue #${sessionObj.queueNumber}`,
        `URGENT RED FLAG (${deterministicFlag.category}) — Interview halted; Emergency Staff Alert displayed with Queue #${sessionObj.queueNumber}.`
      );
      setPatientStage('EMERGENCY_STAFF_ALERT');
      speakText(langDict.ui.emergencyBody);
      return;
    }

    // 2. Gemini 2.5 Flash Adaptive Layman Turn
    setIsAiThinking(true);
    try {
      const aiOut = await processAdaptiveClinicalTurn(sessionObj, nextTranscript, patientLang);
      const replyTime = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });

      const translatedTranscript = nextTranscript.map((t, idx) =>
        idx === nextTranscript.length - 1 && t.sender === 'patient'
          ? {
              ...t,
              textEN: aiOut.englishTranslationOfLatestAnswer || t.textNative,
              triggeredRedFlag: Boolean(aiOut.isEmergencyRedFlag)
            }
          : t
      );

      const mappedSlots = {
        presentingComplaint: aiOut.clinicalSlots?.presentingComplaint || NOT_ASKED_TEXT,
        hpcDetails: {
          onsetAndDuration: aiOut.clinicalSlots?.onsetAndDuration || NOT_ASKED_TEXT,
          locationAndCharacter: aiOut.clinicalSlots?.locationAndCharacter || NOT_ASKED_TEXT,
          severity: aiOut.clinicalSlots?.severity || NOT_ASKED_TEXT,
          triggersAndRelievers: aiOut.clinicalSlots?.triggersAndRelievers || NOT_ASKED_TEXT
        },
        associatedSymptoms: aiOut.clinicalSlots?.associatedSymptoms || [],
        positiveFindings: aiOut.clinicalSlots?.positiveFindings || [],
        negativeFindings: aiOut.clinicalSlots?.negativeFindings || [],
        pastMedicalHistory: aiOut.clinicalSlots?.pastMedicalHistory || NOT_ASKED_TEXT,
        pastSurgicalHistory: aiOut.clinicalSlots?.pastSurgicalHistory || NOT_ASKED_TEXT,
        medications: aiOut.clinicalSlots?.medications || NOT_ASKED_TEXT,
        allergies: aiOut.clinicalSlots?.allergies || NOT_ASKED_TEXT,
        familySocialHistory: aiOut.clinicalSlots?.familySocialHistory || NOT_ASKED_TEXT,
        patientConcerns: aiOut.clinicalSlots?.patientConcerns || NOT_ASKED_TEXT,
        missingInformation: aiOut.clinicalSlots?.missingInformation || []
      };

      // AI-detected emergency warning sign
      if (aiOut.isEmergencyRedFlag) {
        updateSessionById(sessionObj.id, (s) => ({
          ...s,
          status: 'URGENT_ESCALATION',
          medicalLockedOnKiosk: true,
          transcript: translatedTranscript,
          clinicalSlots: mappedSlots,
          redFlag: {
            triggered: true,
            timestamp: replyTime,
            category: aiOut.redFlagCategory || 'High-Risk Emergency Warning Sign',
            reasonEN:
              aiOut.redFlagReasonEnglish ||
              'Patient response indicated a potential medical emergency requiring immediate staff attention.',
            triggerQuoteNative: rawAnswerText
          }
        }));
        appendAudit(
          'SAFETY_ENGINE',
          `Queue #${sessionObj.queueNumber}`,
          `AI Red-Flag Escalation (${aiOut.redFlagCategory || 'Urgent Symptom'}) — Routine questioning stopped.`
        );
        setPatientStage('EMERGENCY_STAFF_ALERT');
        speakText(langDict.ui.emergencyBody);
        return;
      }

      // Interview Completed -> Lock Medical Answers & Show Safe Queue Waiting Slip!
      if (aiOut.isInterviewComplete) {
        updateSessionById(sessionObj.id, (s) => ({
          ...s,
          status: 'COMPLETED',
          medicalLockedOnKiosk: true,
          transcript: translatedTranscript,
          clinicalSlots: mappedSlots
        }));
        appendAudit(
          'PRIVACY_LOCK',
          `Queue #${sessionObj.queueNumber}`,
          'Interview finished; medical answers locked from patient display, showing safe Queue Waiting Slip.'
        );
        setQuickChoices([]);
        setShowPainScale(false);
        setShowEditHistoryDrawer(false);
        setPatientStage('WAITING_SLIP_LOCKED');
        speakText(langDict.ui.waitingSlipBadge);
        return;
      }

      // Append next single layman question
      const nextAiTurn = {
        id: `ai-${Date.now()}`,
        sender: 'ai',
        textNative: aiOut.nextLaymanQuestionTranslated,
        textEN: aiOut.nextLaymanQuestionEnglish,
        timestamp: replyTime
      };

      updateSessionById(sessionObj.id, (s) => ({
        ...s,
        status: 'IN_PROGRESS',
        transcript: [...translatedTranscript, nextAiTurn],
        clinicalSlots: mappedSlots
      }));

      setStepProgress(aiOut.stepProgressNumber || Math.min(7, stepProgress + 1));
      setShowPainScale(Boolean(aiOut.showPainScaleHelper));
      setQuickChoices(aiOut.laymanQuickChoicesTranslated || []);
      speakText(aiOut.nextLaymanQuestionTranslated);
    } finally {
      setIsAiThinking(false);
    }
  };

  const handleSendPatientAnswer = async (overrideText) => {
    const answerText = (typeof overrideText === 'string' ? overrideText : patientTextInput).trim();
    if (!answerText || !activePatientSession || isAiThinking) return;

    const nowTime = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    const ptTurn = {
      id: `pt-${Date.now()}`,
      sender: 'patient',
      textNative: answerText,
      textEN: 'Translating...',
      timestamp: nowTime,
      edited: false
    };

    const updatedTranscript = [...activePatientSession.transcript, ptTurn];
    setPatientTextInput('');
    updateSessionById(activePatientSession.id, (s) => ({ ...s, transcript: updatedTranscript }));
    await processPatientAnswerTurn(activePatientSession, updatedTranscript, answerText);
  };

  // Edit Previous Answer ("Tukar Jawapan Sebelum Ini") without restarting
  const handleSaveEditedTurn = async (turnId) => {
    const cleaned = editingTurnText.trim();
    if (!cleaned || !activePatientSession || isAiThinking) return;

    const idx = activePatientSession.transcript.findIndex((t) => t.id === turnId);
    if (idx === -1) return;

    const rebranched = activePatientSession.transcript.slice(0, idx + 1).map((t, i) =>
      i === idx ? { ...t, textNative: cleaned, edited: true } : t
    );

    setEditingTurnId(null);
    setEditingTurnText('');
    setShowEditHistoryDrawer(false);

    updateSessionById(activePatientSession.id, (s) => ({ ...s, transcript: rebranched }));
    await processPatientAnswerTurn(activePatientSession, rebranched, cleaned);
  };

  // Manual Submit & Show Safe Waiting Slip
  const handleLockAndShowWaitingSlip = () => {
    if (activePatientSession) {
      updateSessionById(activePatientSession.id, (s) => ({
        ...s,
        status: s.status === 'URGENT_ESCALATION' ? 'URGENT_ESCALATION' : 'COMPLETED',
        medicalLockedOnKiosk: true
      }));
      appendAudit(
        'PRIVACY_LOCK',
        `Queue #${activePatientSession.queueNumber}`,
        'Patient locked medical answers and switched to safe Queue Waiting Slip.'
      );
    }
    setPatientTextInput('');
    setQuickChoices([]);
    setShowEditHistoryDrawer(false);
    setPatientStage('WAITING_SLIP_LOCKED');
  };

  // Completely Clear Kiosk Screen for Next Patient
  const handleCloseAndClearKiosk = () => {
    window.speechSynthesis?.cancel();
    setActiveQueueSessionId(null);
    setQueueInputDigits('');
    setQueueLoginError('');
    setPatientTextInput('');
    setQuickChoices([]);
    setShowPainScale(false);
    setShowEditHistoryDrawer(false);
    setFreshGeneratedSlipBanner(null);
    setPatientStage('QUEUE_LOGIN');
  };

  // ==========================================================================
  // LIVE QUEUE CALLING LOGIC (SHARED BY COUNTER & DOCTOR PORTAL)
  // Updates the top Hospital TV Queue Board & notifies the logged-in patient!
  // ==========================================================================
  const handleCallQueueNumberToRoom = (sessionObj, actorLabel) => {
    if (!sessionObj) return;
    setQueueBoard((prev) =>
      sessionObj.module === 'ED'
        ? {
            ...prev,
            edCurrentNumber: sessionObj.queueNumber,
            edCurrentRoom: sessionObj.assignedRoom
          }
        : {
            ...prev,
            clinicCurrentNumber: sessionObj.queueNumber,
            clinicCurrentRoom: sessionObj.assignedRoom
          }
    );

    setSessionsStore((prev) =>
      prev.map((s) =>
        s.module === sessionObj.module
          ? { ...s, isCurrentlyCalled: s.id === sessionObj.id }
          : s
      )
    );

    appendAudit(
      'QUEUE_CALL',
      actorLabel,
      `Called Queue #${sessionObj.queueNumber} to ${sessionObj.assignedRoom}. Live queue display updated.`
    );
    triggerToast(`Queue #${sessionObj.queueNumber} is now being called to ${sessionObj.assignedRoom}!`);
  };

  const handleCounterCallNextSequential = (moduleType) => {
    const currentNum =
      parseInt(
        moduleType === 'ED' ? queueBoard.edCurrentNumber : queueBoard.clinicCurrentNumber,
        10
      ) || 0;
    const candidates = sessionsStore
      .filter((s) => s.module === moduleType && parseInt(s.queueNumber, 10) > currentNum)
      .sort((a, b) => parseInt(a.queueNumber, 10) - parseInt(b.queueNumber, 10));

    if (candidates.length > 0) {
      handleCallQueueNumberToRoom(candidates[0], 'Kaunter Pendaftaran');
    } else {
      triggerToast(`Tiada nombor giliran seterusnya dalam barisan ${moduleType}.`);
    }
  };

  // ==========================================================================
  // STAFF RBAC AUTHENTICATION (COUNTER PIN 1122 vs DOCTOR DR-FARAH / 8899)
  // ==========================================================================
  const handleStaffLogin = (e) => {
    e.preventDefault();
    setStaffAuthError('');

    if (staffRoleTab === 'COUNTER') {
      if (staffPinField === '1122') {
        setShowStaffModal(false);
        setStaffPinField('');
        setActivePortal('COUNTER_PORTAL');
        appendAudit(
          'RBAC_AUTH',
          'Kaunter Pendaftaran',
          'Authenticated into Counter Queue & Registration Portal (Zero clinical record access).'
        );
      } else {
        setStaffAuthError('PIN Kaunter tidak sah. Sila gunakan PIN: 1122');
      }
      return;
    }

    const cleanId = staffIdField.trim().toUpperCase();
    if (cleanId === 'DR-FARAH' && staffPinField === '8899') {
      setAuthenticatedDoctor({
        id: 'DR-FARAH',
        name: 'Dr. Farah Nabila (Medical Officer, MMC #89412)'
      });
      setShowStaffModal(false);
      setStaffPinField('');
      setActivePortal('DOCTOR_PORTAL');
      appendAudit(
        'RBAC_AUTH',
        'Dr. Farah Nabila (DR-FARAH)',
        'Authenticated into English Clinician Portal.'
      );
    } else {
      setStaffAuthError('ID Doktor atau PIN tidak sah. (Demo: ID DR-FARAH, PIN 8899)');
    }
  };

  const handleStaffLogout = () => {
    setAuthenticatedDoctor(null);
    setActivePortal('PATIENT_PORTAL');
  };

  // Counter New Patient Registration -> Auto-assigns next sequential Queue Number!
  const handleCounterRegisterPatient = (e) => {
    e.preventDefault();
    const isED = counterForm.module === 'ED';
    const assignedQNum = String(isED ? queueBoard.nextEdNumber : queueBoard.nextClinicNumber);
    const nowTime = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });

    const newVisit = {
      id: `VISIT-${isED ? 'ED' : 'CL'}-${assignedQNum}`,
      queueNumber: assignedQNum,
      module: counterForm.module,
      assignedRoom:
        counterForm.assignedRoom || (isED ? 'Zon Saringan Kecemasan' : 'Bilik Doktor 3'),
      patientName: counterForm.patientName.trim() || `Pesakit #${assignedQNum}`,
      age: parseInt(counterForm.age, 10) || 45,
      sex: counterForm.sex,
      language: counterForm.language,
      respondentType: 'Self',
      setupCompleted: false,
      medicalLockedOnKiosk: false,
      isCurrentlyCalled: false,
      status: 'READY_FOR_PATIENT',
      createdAt: nowTime,
      previousVisitInfo: 'Didaftarkan di Kaunter Pendaftaran.',
      redFlag: { triggered: false },
      clinicalSlots: createBlankClinicalSlots(),
      transcript: [],
      verifiedSections: {},
      doctorNotes: ''
    };

    setQueueBoard((prev) =>
      isED
        ? { ...prev, nextEdNumber: prev.nextEdNumber + 1 }
        : { ...prev, nextClinicNumber: prev.nextClinicNumber + 1 }
    );
    setSessionsStore((prev) => [...prev, newVisit]);
    setIssuedCounterTicket(newVisit);
    setCounterForm((prev) => ({ ...prev, patientName: '', age: '' }));
    appendAudit(
      'COUNTER_TICKET',
      'Kaunter Pendaftaran',
      `Registered new patient & issued sequential Queue Number #${assignedQNum} (${counterForm.module} - ${newVisit.assignedRoom}).`
    );
  };

  // ==========================================================================
  // DOCTOR PORTAL HELPERS (RED-FLAG FIRST SORTING, VERIFICATION, EMR COPY)
  // ==========================================================================
  const sortedDoctorQueue = [...sessionsStore]
    .filter((s) => (doctorModuleFilter === 'ALL' ? true : s.module === doctorModuleFilter))
    .sort((a, b) => {
      // Red-Flag Escalations ALWAYS top priority, then by Queue Number
      const aUrgent = a.status === 'URGENT_ESCALATION' ? 0 : 1;
      const bUrgent = b.status === 'URGENT_ESCALATION' ? 0 : 1;
      if (aUrgent !== bUrgent) return aUrgent - bUrgent;
      return parseInt(a.queueNumber, 10) - parseInt(b.queueNumber, 10);
    });

  const activeDoctorChart =
    sortedDoctorQueue.find((s) => s.id === selectedDoctorSessionId) || sortedDoctorQueue[0];

  const handleToggleVerifySection = (secKey) => {
    if (!activeDoctorChart) return;
    updateSessionById(activeDoctorChart.id, (s) => ({
      ...s,
      verifiedSections: {
        ...s.verifiedSections,
        [secKey]: !s.verifiedSections?.[secKey]
      }
    }));
  };

  const handleDoctorSignOffChart = () => {
    if (!activeDoctorChart || !authenticatedDoctor) return;
    const nowTime = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    updateSessionById(activeDoctorChart.id, (s) => ({
      ...s,
      status: 'VERIFIED',
      verifiedBy: authenticatedDoctor.name,
      verifiedAt: nowTime,
      verifiedSections: {
        pc: true,
        hpc: true,
        pmh: true,
        meds: true,
        allergies: true,
        concerns: true
      }
    }));
    appendAudit(
      'DOCTOR_VERIFY',
      authenticatedDoctor.name,
      `Verified & signed off structured clinical report for Queue #${activeDoctorChart.queueNumber}.`
    );
    triggerToast(`Queue #${activeDoctorChart.queueNumber} verified by DR. FARAH.`);
  };

  const handleCopyEmrClinicalNote = () => {
    if (!activeDoctorChart) return;
    const cs = activeDoctorChart.clinicalSlots;
    const noteText = [
      `=== MEDIPRE PRE-CONSULTATION CLINICAL NOTE (QUEUE #${activeDoctorChart.queueNumber} | ${activeDoctorChart.module}) ===`,
      `Patient: ${activeDoctorChart.patientName} (${activeDoctorChart.age}y / ${activeDoctorChart.sex}) | Room: ${activeDoctorChart.assignedRoom}`,
      `Interview Language: ${LANGUAGES[activeDoctorChart.language]?.name} | Respondent: ${activeDoctorChart.respondentType}`,
      `Verification Status: ${
        activeDoctorChart.status === 'VERIFIED'
          ? `VERIFIED BY DR. FARAH (${activeDoctorChart.verifiedAt})`
          : 'PATIENT-REPORTED (UNVERIFIED)'
      }`,
      activeDoctorChart.redFlag?.triggered
        ? `\n[URGENT RED-FLAG ALERT - ${activeDoctorChart.redFlag.timestamp}]:\n${activeDoctorChart.redFlag.category}\n${activeDoctorChart.redFlag.reasonEN}\nVerbatim Quote: "${activeDoctorChart.redFlag.triggerQuoteNative}"\n`
        : '',
      `PRESENTING COMPLAINT:\n${cs.presentingComplaint}`,
      `\nHISTORY OF PRESENTING COMPLAINT:\n- Onset & Duration: ${cs.hpcDetails.onsetAndDuration}\n- Location & Character: ${cs.hpcDetails.locationAndCharacter}\n- Severity: ${cs.hpcDetails.severity}\n- Triggers / Relievers: ${cs.hpcDetails.triggersAndRelievers}`,
      `\nASSOCIATED SYMPTOMS:\n${cs.associatedSymptoms.length ? cs.associatedSymptoms.join('; ') : NOT_ASKED_TEXT}`,
      `\nIMPORTANT POSITIVE FINDINGS:\n${cs.positiveFindings.length ? cs.positiveFindings.map((p) => `+ ${p}`).join('\n') : 'None recorded'}`,
      `\nRELEVANT NEGATIVE FINDINGS:\n${cs.negativeFindings.length ? cs.negativeFindings.map((n) => `- ${n}`).join('\n') : 'None recorded'}`,
      `\nPAST MEDICAL / SURGICAL HISTORY:\n- PMH: ${cs.pastMedicalHistory}\n- PSH: ${cs.pastSurgicalHistory}`,
      `\nCURRENT MEDICATIONS:\n${cs.medications}`,
      `\nDRUG & FOOD ALLERGIES:\n${cs.allergies}`,
      `\nPATIENT MAIN CONCERNS:\n${cs.patientConcerns}`,
      `\nMISSING / UNASSESSED INFORMATION:\n${cs.missingInformation.map((m) => `* ${m}`).join('\n')}`,
      activeDoctorChart.doctorNotes ? `\nCLINICIAN NOTES:\n${activeDoctorChart.doctorNotes}` : ''
    ]
      .filter(Boolean)
      .join('\n');

    navigator.clipboard?.writeText(noteText).then(() => {
      triggerToast(`Copied English EMR Clinical Note for Queue #${activeDoctorChart.queueNumber}.`);
    });
  };

  const latestAiQuestion = activePatientSession
    ? [...activePatientSession.transcript].reverse().find((t) => t.sender === 'ai')
    : null;
  const patientAnswerTurns = activePatientSession
    ? activePatientSession.transcript.filter((t) => t.sender === 'patient')
    : [];
  const waitingMetrics = getWaitingMetrics(activePatientSession);

  // Ready sample tickets for easy 1-tap demo testing on the Queue Entry screen
  // NOTE: Labels show strictly generic non-medical test label so zero clinical secrets leak!
  const demoReadyTickets = sessionsStore.filter((s) => !s.medicalLockedOnKiosk);

  // ==========================================================================
  // RENDER 1: PATIENT-FRIENDLY QUEUE & PRE-CONSULTATION PORTAL
  // ==========================================================================
  if (activePortal === 'PATIENT_PORTAL') {
    return (
      <div className="min-h-screen bg-gradient-to-b from-teal-50/80 via-stone-50 to-emerald-50/40 text-slate-800 flex flex-col justify-between font-sans">
        {/* 1. HOSPITAL TV-STYLE LIVE ANONYMOUS QUEUE DISPLAY BANNER (NUMBERS & ROOMS ONLY - NO NAMES!) */}
        <div className="bg-slate-900 text-white border-b border-slate-800 px-3 py-2.5 shadow-sm">
          <div className="max-w-4xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2">
            <div className="flex items-center gap-2 text-xs font-extrabold uppercase tracking-wider text-teal-300">
              <MonitorPlay className="w-4 h-4 text-teal-400 shrink-0" />
              <span>{langDict.ui.liveBoardTitle}</span>
            </div>

            <div className="flex flex-wrap items-center justify-center gap-2 sm:gap-3 text-xs sm:text-sm">
              <div className="px-3 py-1 rounded-xl bg-slate-800 border border-teal-500/40 flex items-center gap-2">
                <span className="text-slate-300 font-semibold">{langDict.ui.clinicBoardLabel} —</span>
                <span className="text-slate-400 text-xs">{langDict.ui.callingNowLabel}:</span>
                <span className="font-mono font-extrabold text-teal-300 text-base">
                  {queueBoard.clinicCurrentNumber}
                </span>
                <span className="text-[11px] px-2 py-0.5 rounded-md bg-teal-950 text-teal-200 font-semibold">
                  {queueBoard.clinicCurrentRoom}
                </span>
              </div>

              <div className="px-3 py-1 rounded-xl bg-slate-800 border border-amber-500/40 flex items-center gap-2">
                <span className="text-slate-300 font-semibold">{langDict.ui.edBoardLabel} —</span>
                <span className="text-slate-400 text-xs">{langDict.ui.callingNowLabel}:</span>
                <span className="font-mono font-extrabold text-amber-300 text-base">
                  {queueBoard.edCurrentNumber}
                </span>
                <span className="text-[11px] px-2 py-0.5 rounded-md bg-amber-950 text-amber-200 font-semibold">
                  {queueBoard.edCurrentRoom}
                </span>
              </div>
            </div>
          </div>
        </div>

        {/* 2. ALWAYS-REACHABLE ACCESSIBILITY & 6-LANGUAGE TOOLBAR */}
        <header className="bg-white/95 backdrop-blur border-b border-teal-100 sticky top-0 z-20 shadow-2xs">
          <div className="max-w-4xl mx-auto px-4 py-3 space-y-2.5">
            <div className="flex flex-wrap items-center justify-between gap-2">
              {/* Brand */}
              <div className="flex items-center gap-2.5">
                <div className="w-10 h-10 rounded-2xl bg-teal-700 text-white flex items-center justify-center shadow-2xs">
                  <HeartHandshake className="w-5 h-5" />
                </div>
                <div>
                  <span className="font-extrabold text-lg text-teal-950 tracking-tight">MediPre</span>
                  <p className="text-xs text-teal-700 font-semibold">{langDict.ui.greetingBadge}</p>
                </div>
              </div>

              {/* Font Size + Read Aloud + Respondent Toggle */}
              <div className="flex flex-wrap items-center gap-1.5">
                {/* Font Size Cycle */}
                <div className="inline-flex rounded-2xl bg-stone-100 p-1 border border-stone-200">
                  {[
                    { id: 'NORMAL', label: langDict.ui.fontNormal },
                    { id: 'LARGE', label: langDict.ui.fontLarge },
                    { id: 'XLARGE', label: langDict.ui.fontXLarge }
                  ].map((f) => (
                    <button
                      key={f.id}
                      type="button"
                      onClick={() => setFontScale(f.id)}
                      className={`px-2.5 py-1 rounded-xl text-xs font-extrabold transition-all ${
                        fontScale === f.id
                          ? 'bg-teal-700 text-white shadow-2xs'
                          : 'text-slate-700 hover:bg-stone-200/70'
                      }`}
                    >
                      {f.label}
                    </button>
                  ))}
                </div>

                {/* Read Aloud Toggle */}
                <button
                  type="button"
                  onClick={() => {
                    const next = !autoTts;
                    setAutoTts(next);
                    if (next && latestAiQuestion) {
                      setTimeout(() => speakText(latestAiQuestion.textNative, true), 120);
                    } else {
                      window.speechSynthesis?.cancel();
                    }
                  }}
                  className={`px-3 py-1.5 rounded-2xl text-xs font-extrabold border flex items-center gap-1.5 transition-colors ${
                    autoTts
                      ? 'bg-teal-700 text-white border-teal-700'
                      : 'bg-white text-slate-700 border-stone-300 hover:bg-stone-100'
                  }`}
                >
                  {autoTts ? <Volume2 className="w-4 h-4" /> : <VolumeX className="w-4 h-4" />}
                  <span>{autoTts ? langDict.ui.ttsAutoOn : langDict.ui.ttsAutoOff}</span>
                </button>
              </div>
            </div>

            {/* 6-Language Selector + Respondent Toggle (when logged in) */}
            <div className="flex flex-wrap items-center justify-between gap-2 pt-0.5">
              <div className="flex items-center gap-1.5 overflow-x-auto pb-0.5">
                {Object.values(LANGUAGES).map((l) => (
                  <button
                    key={l.code}
                    type="button"
                    onClick={() => handleSelectLanguage(l.code)}
                    className={`px-3 py-1.5 rounded-full text-xs font-extrabold whitespace-nowrap border transition-all ${
                      patientLang === l.code
                        ? 'bg-teal-700 text-white border-teal-700 shadow-2xs'
                        : 'bg-stone-50 text-slate-700 border-stone-200 hover:bg-teal-50'
                    }`}
                  >
                    {l.nativeName}
                  </button>
                ))}
              </div>

              {activePatientSession && patientStage === 'INTERVIEW' && (
                <div className="inline-flex rounded-2xl bg-teal-50 p-1 border border-teal-200">
                  <button
                    type="button"
                    onClick={() => handleToggleRespondent('Self')}
                    className={`px-3 py-1 rounded-xl text-xs font-extrabold flex items-center gap-1 transition-all ${
                      activePatientSession.respondentType === 'Self'
                        ? 'bg-teal-700 text-white'
                        : 'text-teal-900 hover:bg-teal-100'
                    }`}
                  >
                    <User className="w-3.5 h-3.5" />
                    <span>{langDict.ui.selfOption}</span>
                  </button>
                  <button
                    type="button"
                    onClick={() => handleToggleRespondent('Caregiver')}
                    className={`px-3 py-1 rounded-xl text-xs font-extrabold flex items-center gap-1 transition-all ${
                      activePatientSession.respondentType === 'Caregiver'
                        ? 'bg-teal-700 text-white'
                        : 'text-teal-900 hover:bg-teal-100'
                    }`}
                  >
                    <Users className="w-3.5 h-3.5" />
                    <span>{langDict.ui.caregiverOption}</span>
                  </button>
                </div>
              )}
            </div>
          </div>
        </header>

        {/* 3. MAIN PATIENT CONTENT CONTAINER */}
        <main className="max-w-3xl w-full mx-auto px-4 py-6 flex-1 flex flex-col justify-center space-y-4">
          {/* ================================================================
              LIVE "KAD GILIRAN ANDA" (SHOWN DURING INTERVIEW & WAITING SLIP)
             ================================================================ */}
          {activePatientSession &&
            waitingMetrics &&
            (patientStage === 'INTERVIEW' || patientStage === 'WAITING_SLIP_LOCKED') && (
              <div className="space-y-3">
                {/* Visual Alert Banner if Doctor Calls This Patient's Queue Number! */}
                {waitingMetrics.isMyTurnCalled && (
                  <div className="p-4 sm:p-5 rounded-3xl bg-emerald-600 text-white shadow-lg border-2 border-emerald-800 flex items-center gap-4 animate-pulse">
                    <div className="w-12 h-12 rounded-2xl bg-white/20 flex items-center justify-center shrink-0">
                      <BellRing className="w-7 h-7 text-white" />
                    </div>
                    <div>
                      <div className="font-extrabold text-base sm:text-xl">
                        {langDict.ui.calledBannerFmt(
                          activePatientSession.queueNumber,
                          waitingMetrics.room
                        )}
                      </div>
                      <p className="text-xs sm:text-sm text-emerald-50 mt-0.5">
                        {langDict.ui.calledBannerSub}
                      </p>
                    </div>
                  </div>
                )}

                {/* Patient's Personal Kad Giliran Anda */}
                <div className="bg-white rounded-3xl border-2 border-teal-200 shadow-xs p-4 sm:p-5">
                  <div className="flex flex-wrap items-center justify-between gap-2 mb-3">
                    <div className="flex items-center gap-2 text-xs sm:text-sm font-extrabold text-teal-900 uppercase tracking-wide">
                      <Ticket className="w-4 h-4 text-teal-700" />
                      <span>{langDict.ui.yourQueueCardTitle}</span>
                    </div>
                    <span className="px-3 py-1 rounded-full bg-teal-50 border border-teal-200 text-xs font-extrabold text-teal-900">
                      {waitingMetrics.room}
                    </span>
                  </div>

                  <div className="grid grid-cols-3 gap-2.5 text-center">
                    <div className="p-3 rounded-2xl bg-teal-700 text-white">
                      <div className="text-[11px] uppercase font-bold text-teal-100">
                        {langDict.ui.yourNumberLabel}
                      </div>
                      <div className="text-2xl sm:text-3xl font-mono font-extrabold tracking-wider mt-0.5">
                        {activePatientSession.queueNumber}
                      </div>
                    </div>

                    <div className="p-3 rounded-2xl bg-stone-100 border border-stone-200">
                      <div className="text-[11px] uppercase font-bold text-slate-500">
                        {langDict.ui.currentCalledLabel}
                      </div>
                      <div className="text-2xl sm:text-3xl font-mono font-extrabold text-slate-800 mt-0.5">
                        {waitingMetrics.currentCalledStr}
                      </div>
                    </div>

                    <div className="p-3 rounded-2xl bg-amber-50 border border-amber-200 flex flex-col justify-center">
                      <div className="text-xs sm:text-sm font-extrabold text-amber-950 leading-snug">
                        {waitingMetrics.isMyTurnCalled
                          ? langDict.ui.callingNowLabel + '!'
                          : waitingMetrics.ahead === 0
                          ? langDict.ui.peopleAheadZero
                          : langDict.ui.peopleAheadFmt(waitingMetrics.ahead)}
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            )}

          {/* ================================================================
              STAGE A: PATIENT QUEUE NUMBER ENTRY SCREEN (MESRA WARGA EMAS)
             ================================================================ */}
          {patientStage === 'QUEUE_LOGIN' && (
            <div className="bg-white rounded-3xl border border-teal-100 shadow-md p-6 sm:p-8 space-y-6">
              <div className="text-center space-y-2">
                <div className="w-14 h-14 rounded-3xl bg-teal-50 text-teal-700 border border-teal-100 flex items-center justify-center mx-auto">
                  <Ticket className="w-7 h-7" />
                </div>
                <h1 className={`${textScale.heading} font-extrabold text-slate-900`}>
                  {langDict.ui.welcomeHeading}
                </h1>
                <p className={`${textScale.body} text-slate-600 max-w-xl mx-auto leading-relaxed`}>
                  {langDict.ui.welcomeSub}
                </p>
              </div>

              {/* Large Tactile 4-Digit Queue Number Keypad */}
              <div className="bg-stone-50/80 rounded-3xl border border-stone-200 p-5 sm:p-6 space-y-4">
                <div className="text-center">
                  <h2 className="text-lg sm:text-xl font-extrabold text-slate-900">
                    {langDict.ui.enterQueueTitle}
                  </h2>
                  <p className="text-xs sm:text-sm text-slate-500 mt-0.5">
                    {langDict.ui.enterQueueDesc}
                  </p>
                </div>

                {/* 4-Digit Ticket Boxes */}
                <div className="flex justify-center gap-3">
                  {[0, 1, 2, 3].map((idx) => (
                    <div
                      key={idx}
                      className={`w-14 h-16 sm:w-16 sm:h-18 rounded-2xl border-2 flex items-center justify-center text-2xl sm:text-3xl font-mono font-extrabold transition-all ${
                        queueInputDigits[idx]
                          ? 'border-teal-700 bg-teal-50 text-teal-950 shadow-2xs'
                          : 'border-stone-300 bg-white text-stone-300'
                      }`}
                    >
                      {queueInputDigits[idx] || '–'}
                    </div>
                  ))}
                </div>

                {queueLoginError && (
                  <div className="p-3.5 rounded-2xl bg-rose-50 border border-rose-200 text-rose-900 text-xs sm:text-sm font-bold text-center">
                    {queueLoginError}
                  </div>
                )}

                {/* Tactile Keypad (0-9, Padam, Masuk) */}
                <div className="max-w-xs mx-auto grid grid-cols-3 gap-2.5">
                  {['1', '2', '3', '4', '5', '6', '7', '8', '9'].map((digit) => (
                    <button
                      key={digit}
                      type="button"
                      onClick={() => handleKeypadDigit(digit)}
                      className="h-14 sm:h-16 rounded-2xl bg-white hover:bg-teal-50 active:bg-teal-100 border-2 border-stone-200 hover:border-teal-500 text-xl sm:text-2xl font-extrabold text-slate-800 shadow-2xs transition-all"
                    >
                      {digit}
                    </button>
                  ))}

                  <button
                    type="button"
                    onClick={() => {
                      setQueueInputDigits('');
                      setQueueLoginError('');
                    }}
                    className="h-14 sm:h-16 rounded-2xl bg-stone-200/80 hover:bg-stone-300 text-slate-700 font-extrabold text-xs sm:text-sm flex items-center justify-center gap-1"
                  >
                    <Delete className="w-4 h-4" />
                    <span>{langDict.ui.clearBtn}</span>
                  </button>

                  <button
                    type="button"
                    onClick={() => handleKeypadDigit('0')}
                    className="h-14 sm:h-16 rounded-2xl bg-white hover:bg-teal-50 border-2 border-stone-200 hover:border-teal-500 text-xl sm:text-2xl font-extrabold text-slate-800 shadow-2xs"
                  >
                    0
                  </button>

                  <button
                    type="button"
                    disabled={queueInputDigits.length !== 4}
                    onClick={() => handleQueueNumberSubmit()}
                    className="h-14 sm:h-16 rounded-2xl bg-teal-700 hover:bg-teal-800 disabled:opacity-35 text-white font-extrabold text-xs sm:text-sm flex items-center justify-center gap-1 shadow-xs"
                  >
                    <span>{langDict.ui.enterBtn}</span>
                    <ArrowRight className="w-4 h-4" />
                  </button>
                </div>
              </div>

              {/* 1-Tap Demo Tickets & Instant New QR Queue Slip Generator */}
              <div className="space-y-3 pt-1">
                <div className="text-xs font-extrabold uppercase tracking-wider text-slate-500 text-center">
                  {langDict.ui.demoSectionTitle}
                </div>

                <div className="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                  {demoReadyTickets.slice(0, 2).map((ticket) => (
                    <button
                      key={ticket.id}
                      type="button"
                      onClick={() => launchQueueSession(ticket, patientLang)}
                      className={`p-3.5 rounded-2xl border-2 text-left transition-all flex items-center justify-between gap-2 ${
                        ticket.module === 'ED'
                          ? 'bg-amber-50/70 hover:bg-amber-100/70 border-amber-300'
                          : 'bg-teal-50/60 hover:bg-teal-100/70 border-teal-300'
                      }`}
                    >
                      <div>
                        <div className="flex items-center gap-1.5">
                          <span className="px-2 py-0.5 rounded-lg bg-slate-900 text-white font-mono font-extrabold text-xs">
                            Tiket {ticket.queueNumber}
                          </span>
                          <span className="text-xs font-extrabold text-slate-800">
                            {ticket.module === 'ED' ? 'Kecemasan (ED)' : 'Klinik Perubatan'}
                          </span>
                        </div>
                        <div className="text-xs text-slate-600 font-semibold mt-1">
                          {ticket.patientName.split(' ').slice(0, 2).join(' ')} — Baru Mula ({ticket.assignedRoom})
                        </div>
                      </div>
                      <ArrowRight className="w-5 h-5 text-teal-800 shrink-0" />
                    </button>
                  ))}
                </div>

                <button
                  type="button"
                  onClick={handleSimulateNewQrQueueTicket}
                  className="w-full py-3.5 px-5 rounded-2xl bg-slate-900 hover:bg-slate-800 text-white font-extrabold text-sm sm:text-base flex items-center justify-center gap-2.5 shadow-xs transition-colors"
                >
                  <QrCode className="w-5 h-5 text-teal-400" />
                  <span>{langDict.ui.newQrTicketBtn}</span>
                </button>
              </div>

              {/* PDPA Privacy Assurance */}
              <div className="p-3.5 rounded-2xl bg-emerald-50/80 border border-emerald-200 flex items-center gap-3 text-xs sm:text-sm text-emerald-950">
                <ShieldCheck className="w-5 h-5 text-emerald-700 shrink-0" />
                <span>{langDict.ui.privacyAssurance}</span>
              </div>
            </div>
          )}

          {/* ================================================================
              STAGE B: ONE-QUESTION-AT-A-TIME LAYMAN INTERVIEW
             ================================================================ */}
          {patientStage === 'INTERVIEW' && activePatientSession && (
            <div className="space-y-4">
              {freshGeneratedSlipBanner && (
                <div className="p-3.5 rounded-2xl bg-teal-900 text-white text-xs sm:text-sm font-bold flex items-center justify-between gap-2">
                  <span>
                    Tiket Giliran Baru Anda ialah <strong className="font-mono text-base underline">{freshGeneratedSlipBanner}</strong> ({activePatientSession.assignedRoom}).
                  </span>
                  <button
                    type="button"
                    onClick={() => setFreshGeneratedSlipBanner(null)}
                    className="text-teal-200 hover:text-white px-2"
                  >
                    ✕
                  </button>
                </div>
              )}

              {/* "Tukar Jawapan Sebelum Ini" Drawer */}
              {patientAnswerTurns.length > 0 && (
                <div className="bg-white rounded-3xl border border-teal-100 shadow-2xs overflow-hidden">
                  <button
                    type="button"
                    onClick={() => setShowEditHistoryDrawer((prev) => !prev)}
                    className="w-full px-5 py-3.5 flex items-center justify-between text-xs sm:text-sm font-extrabold text-teal-900 hover:bg-teal-50/60"
                  >
                    <span className="flex items-center gap-2">
                      <Edit3 className="w-4 h-4 text-teal-700" />
                      <span>
                        {langDict.ui.editPrevBtn} ({patientAnswerTurns.length})
                      </span>
                    </span>
                    {showEditHistoryDrawer ? (
                      <ChevronUp className="w-4 h-4" />
                    ) : (
                      <ChevronDown className="w-4 h-4" />
                    )}
                  </button>

                  {showEditHistoryDrawer && (
                    <div className="px-5 pb-4 pt-1 space-y-2.5 border-t border-stone-100">
                      {patientAnswerTurns.map((turn, i) => (
                        <div
                          key={turn.id}
                          className="p-3.5 rounded-2xl bg-stone-50 border border-stone-200"
                        >
                          {editingTurnId === turn.id ? (
                            <div className="space-y-2">
                              <input
                                type="text"
                                value={editingTurnText}
                                onChange={(e) => setEditingTurnText(e.target.value)}
                                className="w-full px-3.5 py-2.5 rounded-xl border-2 border-teal-600 bg-white text-sm sm:text-base"
                              />
                              <div className="flex items-center gap-2">
                                <button
                                  type="button"
                                  onClick={() => handleSaveEditedTurn(turn.id)}
                                  className="px-4 py-1.5 rounded-xl bg-teal-700 text-white text-xs font-extrabold"
                                >
                                  {langDict.ui.saveWord}
                                </button>
                                <button
                                  type="button"
                                  onClick={() => setEditingTurnId(null)}
                                  className="px-3 py-1.5 rounded-xl bg-stone-200 text-slate-700 text-xs font-bold"
                                >
                                  {langDict.ui.cancelWord}
                                </button>
                              </div>
                            </div>
                          ) : (
                            <div className="flex items-center justify-between gap-3">
                              <span className={`${textScale.body} font-semibold text-slate-800`}>
                                {i + 1}. {turn.textNative}
                              </span>
                              <button
                                type="button"
                                onClick={() => {
                                  setEditingTurnId(turn.id);
                                  setEditingTurnText(turn.textNative);
                                }}
                                className="px-3 py-1.5 rounded-xl bg-white border border-stone-300 hover:border-teal-600 text-xs font-extrabold text-teal-800 shrink-0"
                              >
                                {langDict.ui.editWord}
                              </button>
                            </div>
                          )}
                        </div>
                      ))}
                    </div>
                  )}
                </div>
              )}

              {/* SINGLE QUESTION CARD */}
              <div className="bg-white rounded-3xl border border-teal-100 shadow-md p-6 sm:p-8 space-y-6">
                {/* Progress Bar + Early Submit Button */}
                <div className="space-y-2">
                  <div className="flex flex-wrap items-center justify-between gap-2">
                    <span className="text-xs font-extrabold text-teal-800">
                      {langDict.ui.stepProgressFmt(stepProgress, 7)}
                    </span>
                    <button
                      type="button"
                      onClick={handleLockAndShowWaitingSlip}
                      className="text-xs font-extrabold text-slate-600 hover:text-teal-900 px-3 py-1.5 rounded-full bg-stone-100 hover:bg-stone-200 transition-colors"
                    >
                      {langDict.ui.finishEarlyBtn}
                    </button>
                  </div>
                  <div className="w-full h-2.5 bg-stone-100 rounded-full overflow-hidden">
                    <div
                      className="h-full bg-teal-600 rounded-full transition-all duration-300"
                      style={{ width: `${Math.min(100, Math.round((stepProgress / 7) * 100))}%` }}
                    />
                  </div>
                </div>

                {/* Current Question Display */}
                {isAiThinking ? (
                  <div className="py-10 flex flex-col items-center justify-center text-center gap-3">
                    <RefreshCw className="w-9 h-9 text-teal-600 animate-spin" />
                    <p className={`${textScale.body} font-bold text-teal-900`}>
                      {langDict.ui.thinkingText}
                    </p>
                  </div>
                ) : (
                  <div className="p-5 sm:p-6 rounded-3xl bg-teal-50/60 border border-teal-100 space-y-4">
                    <p className={`${textScale.question} font-extrabold text-slate-900`}>
                      {latestAiQuestion?.textNative}
                    </p>

                    <button
                      type="button"
                      onClick={() => speakText(latestAiQuestion?.textNative, true)}
                      className="inline-flex items-center gap-2 px-4 py-2 rounded-2xl bg-white hover:bg-teal-50 text-teal-900 border border-teal-200 text-xs sm:text-sm font-extrabold shadow-2xs"
                    >
                      <Volume2 className="w-4 h-4 text-teal-700" />
                      <span>{langDict.ui.listenBtn}</span>
                    </button>
                  </div>
                )}

                {/* Visual Emoji 1-10 Pain Scale Helper */}
                {!isAiThinking && showPainScale && (
                  <div className="space-y-2.5">
                    <p className="text-xs sm:text-sm font-extrabold text-slate-700">
                      {langDict.ui.painSliderTitle}
                    </p>
                    <div className="grid grid-cols-2 gap-2.5">
                      {langDict.ui.painLevels.map((lvl, idx) => (
                        <button
                          key={idx}
                          type="button"
                          onClick={() => handleSendPatientAnswer(lvl.desc)}
                          className={`p-3.5 rounded-2xl border-2 font-extrabold text-left flex items-center gap-3 transition-transform active:scale-98 ${lvl.cls}`}
                        >
                          <span className="text-2xl">{lvl.emoji}</span>
                          <span className={fontScale === 'XLARGE' ? 'text-lg' : 'text-sm sm:text-base'}>
                            {lvl.label}
                          </span>
                        </button>
                      ))}
                    </div>
                  </div>
                )}

                {/* Large Quick-Tap Suggestion Chips */}
                {!isAiThinking && quickChoices.length > 0 && (
                  <div className="space-y-2.5">
                    <p className="text-xs sm:text-sm font-semibold text-slate-500">
                      {langDict.ui.quickTapLabel}
                    </p>
                    <div className="flex flex-wrap gap-2.5">
                      {quickChoices.map((chip, idx) => (
                        <button
                          key={idx}
                          type="button"
                          onClick={() => handleSendPatientAnswer(chip)}
                          className={`${textScale.chip} rounded-2xl bg-stone-100 hover:bg-teal-50 active:bg-teal-100 text-slate-800 hover:text-teal-950 font-bold border border-stone-200 hover:border-teal-500 transition-all text-left`}
                        >
                          {chip}
                        </button>
                      ))}
                    </div>
                  </div>
                )}

                {/* Voice Mic Button + Free-Text Layman Answer Input */}
                <div className="space-y-3 pt-2 border-t border-stone-100">
                  {micFallbackMsg && (
                    <div className="p-3 rounded-2xl bg-amber-50 border border-amber-200 text-xs sm:text-sm text-amber-950 flex items-center justify-between">
                      <span>{micFallbackMsg}</span>
                      <button
                        type="button"
                        onClick={() => setMicFallbackMsg('')}
                        className="font-extrabold ml-2"
                      >
                        ✕
                      </button>
                    </div>
                  )}

                  <div className="flex flex-col sm:flex-row gap-2.5">
                    <button
                      type="button"
                      disabled={isAiThinking}
                      onClick={handleToggleVoiceMic}
                      className={`py-4 px-5 rounded-2xl font-extrabold text-sm sm:text-base flex items-center justify-center gap-2 border-2 transition-all shrink-0 ${
                        isListeningMic
                          ? 'bg-rose-600 text-white border-rose-600 animate-pulse'
                          : 'bg-teal-50 hover:bg-teal-100 text-teal-900 border-teal-200'
                      }`}
                    >
                      {isListeningMic ? <MicOff className="w-5 h-5" /> : <Mic className="w-5 h-5 text-teal-700" />}
                      <span>{isListeningMic ? langDict.ui.micBtnListening : langDict.ui.micBtnIdle}</span>
                    </button>

                    <input
                      type="text"
                      disabled={isAiThinking}
                      value={patientTextInput}
                      onChange={(e) => setPatientTextInput(e.target.value)}
                      onKeyDown={(e) => {
                        if (e.key === 'Enter') {
                          e.preventDefault();
                          handleSendPatientAnswer();
                        }
                      }}
                      placeholder={langDict.ui.inputPlaceholder}
                      className={`flex-1 px-4 py-4 rounded-2xl border-2 border-stone-300 focus:border-teal-600 focus:outline-none bg-stone-50/50 focus:bg-white ${textScale.body}`}
                    />
                  </div>

                  <button
                    type="button"
                    disabled={isAiThinking || !patientTextInput.trim()}
                    onClick={() => handleSendPatientAnswer()}
                    className="w-full py-4 px-6 rounded-2xl bg-teal-700 hover:bg-teal-800 disabled:opacity-35 text-white font-extrabold text-base sm:text-lg shadow-xs flex items-center justify-center gap-2"
                  >
                    <span>{langDict.ui.sendBtn}</span>
                    <ArrowRight className="w-5 h-5" />
                  </button>
                </div>
              </div>
            </div>
          )}

          {/* ================================================================
              STAGE C: SAFE WAITING SLIP SCREEN (MEDICAL ANSWERS LOCKED/WIPED!)
             ================================================================ */}
          {patientStage === 'WAITING_SLIP_LOCKED' && activePatientSession && (
            <div className="bg-white rounded-3xl border-2 border-teal-200 shadow-md p-6 sm:p-9 text-center space-y-6">
              <div className="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-emerald-100 text-emerald-900 text-xs sm:text-sm font-extrabold">
                <CheckCircle2 className="w-4 h-4 text-emerald-700" />
                <span>{langDict.ui.waitingSlipBadge}</span>
              </div>

              <div className="space-y-2">
                <h2 className={`${textScale.heading} font-extrabold text-slate-900`}>
                  {langDict.ui.waitingSlipTitle}
                </h2>
                <p className={`${textScale.body} text-slate-600 max-w-lg mx-auto leading-relaxed`}>
                  {langDict.ui.waitingSlipDesc}
                </p>
              </div>

              {/* Huge Printable-Style Queue Slip Summary (NO MEDICAL ANSWERS SHOWN!) */}
              <div className="max-w-md mx-auto p-6 rounded-3xl bg-stone-50 border-2 border-dashed border-teal-400 space-y-3">
                <div className="text-xs font-extrabold uppercase tracking-wider text-slate-500">
                  {langDict.ui.yourNumberLabel}
                </div>
                <div className="text-5xl sm:text-6xl font-mono font-extrabold text-teal-900 tracking-widest">
                  {activePatientSession.queueNumber}
                </div>
                <div className="text-sm sm:text-base font-extrabold text-slate-800">
                  {activePatientSession.assignedRoom}
                </div>
                <div className="pt-2 border-t border-stone-200 flex items-center justify-center gap-2 text-xs text-slate-500 font-semibold">
                  <Lock className="w-3.5 h-3.5 text-teal-700" />
                  <span>Jawapan kesihatan dikunci & hanya boleh dibuka oleh Doktor</span>
                </div>
              </div>

              <div className="space-y-3 pt-1">
                <button
                  type="button"
                  onClick={handleCloseAndClearKiosk}
                  className="w-full sm:w-auto px-8 py-4 rounded-2xl bg-slate-900 hover:bg-slate-800 text-white font-extrabold text-sm sm:text-base shadow-xs"
                >
                  {langDict.ui.closeClearKioskBtn}
                </button>
                <p className="text-xs text-stone-500 font-medium">
                  {langDict.ui.autoTimeoutFmt(kioskTimeoutSec)}
                </p>
              </div>
            </div>
          )}

          {/* ================================================================
              STAGE D: HIGH-CONTRAST MULTILINGUAL EMERGENCY STAFF ALERT SCREEN
              Shows HUGE Queue Number so nurses/triage identify patient fast!
             ================================================================ */}
          {patientStage === 'EMERGENCY_STAFF_ALERT' && activePatientSession && (
            <div className="bg-white rounded-3xl border-4 border-rose-600 shadow-2xl p-6 sm:p-9 text-center space-y-6">
              <div className="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-rose-600 text-white text-xs sm:text-sm font-extrabold animate-pulse">
                <AlertOctagon className="w-5 h-5" />
                <span>{langDict.ui.emergencyAlertBadge}</span>
              </div>

              {/* Huge Queue Number Badge for Immediate Staff Identification */}
              <div className="max-w-sm mx-auto p-5 rounded-3xl bg-rose-600 text-white shadow-md">
                <div className="text-xs uppercase font-extrabold tracking-widest text-rose-100">
                  NOMBOR GILIRAN / QUEUE NUMBER
                </div>
                <div className="text-6xl sm:text-7xl font-mono font-extrabold tracking-widest mt-1">
                  {activePatientSession.queueNumber}
                </div>
                <div className="text-sm font-bold text-rose-100 mt-1">
                  {activePatientSession.assignedRoom}
                </div>
              </div>

              <div className="space-y-3">
                <h2 className={`${textScale.heading} font-extrabold text-rose-700`}>
                  {langDict.ui.emergencyHeading}
                </h2>
                <p className={`${textScale.question} font-bold text-slate-900`}>
                  {langDict.ui.emergencyBody}
                </p>
              </div>

              {/* Bilingual BM + EN Nurse Action Strip */}
              <div className="p-4 rounded-2xl bg-rose-50 border-2 border-rose-200 text-xs sm:text-sm text-rose-950 font-bold space-y-1 text-left">
                <div>
                  BM (Untuk Staf/Jururawat): Giliran #{activePatientSession.queueNumber} melaporkan tanda amaran kecemasan. Soal selidik dihentikan serta-merta untuk pemeriksaan manusia segera.
                </div>
                <div className="text-rose-800 font-semibold">
                  EN (Staff Alert): Queue #{activePatientSession.queueNumber} triggered an emergency red-flag symptom check. Routine intake halted immediately.
                </div>
              </div>

              <button
                type="button"
                onClick={handleCloseAndClearKiosk}
                className="px-6 py-3.5 rounded-2xl bg-stone-200 hover:bg-stone-300 text-slate-800 font-extrabold text-xs sm:text-sm"
              >
                {langDict.ui.closeClearKioskBtn}
              </button>
            </div>
          )}
        </main>

        {/* 4. DISCRETE HOSPITAL STAFF ACCESS FOOTER (RBAC PROTECTED) */}
        <footer className="py-3.5 px-4 border-t border-stone-200 bg-white/70">
          <div className="max-w-4xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-stone-500">
            <span>MediPre Hospital Queue & Pre-Consultation • Patuh Privasi PDPA 2010</span>
            <button
              type="button"
              onClick={() => {
                setStaffAuthError('');
                setStaffPinField('');
                setShowStaffModal(true);
              }}
              className="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl text-stone-600 hover:text-slate-900 hover:bg-stone-200/70 font-bold transition-colors"
            >
              <Lock className="w-3.5 h-3.5" />
              <span>Akses Staf Hospital (Kaunter / Doktor)</span>
            </button>
          </div>
        </footer>

        {/* STAFF ROLE AUTHENTICATION MODAL */}
        {showStaffModal && (
          <div className="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
            <div className="bg-white rounded-3xl max-w-md w-full p-6 sm:p-7 shadow-2xl border border-slate-200 space-y-5">
              <div className="flex items-start justify-between gap-3">
                <div className="flex items-center gap-2.5">
                  <div className="w-10 h-10 rounded-2xl bg-slate-900 text-white flex items-center justify-center">
                    <KeyRound className="w-5 h-5" />
                  </div>
                  <div>
                    <h3 className="font-extrabold text-base text-slate-900">Akses Staf Hospital</h3>
                    <p className="text-xs text-slate-500">Pengasingan Akses Kaunter & Doktor (PDPA RBAC)</p>
                  </div>
                </div>
                <button
                  type="button"
                  onClick={() => setShowStaffModal(false)}
                  className="p-1.5 rounded-xl text-slate-400 hover:text-slate-700 hover:bg-slate-100"
                >
                  <X className="w-5 h-5" />
                </button>
              </div>

              <div className="grid grid-cols-2 gap-1.5 bg-slate-100 p-1.5 rounded-2xl">
                <button
                  type="button"
                  onClick={() => {
                    setStaffRoleTab('DOCTOR');
                    setStaffIdField('DR-FARAH');
                    setStaffPinField('');
                    setStaffAuthError('');
                  }}
                  className={`py-2.5 px-3 rounded-xl text-xs font-extrabold flex items-center justify-center gap-1.5 transition-all ${
                    staffRoleTab === 'DOCTOR' ? 'bg-white text-teal-900 shadow-2xs' : 'text-slate-600'
                  }`}
                >
                  <Stethoscope className="w-4 h-4" />
                  <span>Doktor Sahaja</span>
                </button>
                <button
                  type="button"
                  onClick={() => {
                    setStaffRoleTab('COUNTER');
                    setStaffPinField('');
                    setStaffAuthError('');
                  }}
                  className={`py-2.5 px-3 rounded-xl text-xs font-extrabold flex items-center justify-center gap-1.5 transition-all ${
                    staffRoleTab === 'COUNTER' ? 'bg-white text-slate-900 shadow-2xs' : 'text-slate-600'
                  }`}
                >
                  <Ticket className="w-4 h-4" />
                  <span>Kaunter Pendaftaran</span>
                </button>
              </div>

              <form onSubmit={handleStaffLogin} className="space-y-4">
                {staffRoleTab === 'DOCTOR' ? (
                  <>
                    <div className="p-3 rounded-2xl bg-teal-50 border border-teal-200 text-xs text-teal-950 space-y-1">
                      <div className="font-extrabold">Clinician Portal (100% English Medical Summary)</div>
                      <div>
                        Demo Login: ID <code className="font-mono font-bold">DR-FARAH</code> • PIN{' '}
                        <code className="font-mono font-bold">8899</code>
                      </div>
                    </div>
                    <div>
                      <label className="block text-xs font-bold text-slate-700 mb-1">Doctor ID</label>
                      <input
                        type="text"
                        required
                        value={staffIdField}
                        onChange={(e) => setStaffIdField(e.target.value)}
                        className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-mono uppercase"
                      />
                    </div>
                    <div>
                      <label className="block text-xs font-bold text-slate-700 mb-1">Security PIN</label>
                      <input
                        type="password"
                        required
                        placeholder="8899"
                        value={staffPinField}
                        onChange={(e) => setStaffPinField(e.target.value)}
                        className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-mono"
                      />
                    </div>
                  </>
                ) : (
                  <>
                    <div className="p-3 rounded-2xl bg-stone-100 border border-stone-200 text-xs text-slate-700 space-y-1">
                      <div className="font-extrabold text-slate-900">
                        Kaunter Giliran & Pendaftaran (Tiada Akses Klinikal)
                      </div>
                      <div>
                        Keluarkan Tiket Nombor Giliran & panggil giliran tanpa melihat aduan/rekod perubatan pesakit. (PIN Demo:{' '}
                        <code className="font-mono font-bold">1122</code>)
                      </div>
                    </div>
                    <div>
                      <label className="block text-xs font-bold text-slate-700 mb-1">PIN Staf Kaunter</label>
                      <input
                        type="password"
                        required
                        placeholder="1122"
                        value={staffPinField}
                        onChange={(e) => setStaffPinField(e.target.value)}
                        className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-mono"
                      />
                    </div>
                  </>
                )}

                {staffAuthError && (
                  <div className="p-3 rounded-xl bg-rose-50 border border-rose-200 text-xs font-bold text-rose-800">
                    {staffAuthError}
                  </div>
                )}

                <button
                  type="submit"
                  className="w-full py-3 rounded-2xl bg-slate-900 hover:bg-slate-800 text-white font-extrabold text-sm flex items-center justify-center gap-2"
                >
                  <Lock className="w-4 h-4" />
                  <span>Log Masuk</span>
                </button>
              </form>
            </div>
          </div>
        )}
      </div>
    );
  }

  // ==========================================================================
  // RENDER 2: KAUNTER PENDAFTARAN PORTAL (PIN: 1122 — QUEUE & TICKET SLIPS ONLY, ZERO CLINICAL DATA!)
  // ==========================================================================
  if (activePortal === 'COUNTER_PORTAL') {
    return (
      <div className="min-h-screen bg-slate-50 text-slate-900 flex flex-col font-sans">
        <header className="bg-slate-900 text-white px-4 py-3.5 shadow-sm">
          <div className="max-w-6xl mx-auto flex flex-wrap items-center justify-between gap-3">
            <div className="flex items-center gap-3">
              <div className="w-10 h-10 rounded-xl bg-teal-600 flex items-center justify-center">
                <Ticket className="w-5 h-5" />
              </div>
              <div>
                <div className="flex items-center gap-2">
                  <h1 className="font-extrabold text-base">MediPre — Kaunter Pendaftaran & Pengurusan Giliran</h1>
                  <span className="text-[10px] font-extrabold uppercase px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 border border-amber-400/30">
                    Data Klinikal Disekat (PDPA)
                  </span>
                </div>
                <p className="text-xs text-slate-400">
                  Nombor Giliran yang dikeluarkan pada tiket adalah nombor log masuk pesakit di kiosk/telefon
                </p>
              </div>
            </div>

            <button
              type="button"
              onClick={handleStaffLogout}
              className="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-extrabold flex items-center gap-1.5"
            >
              <LogOut className="w-4 h-4" />
              <span>Log Keluar ke Skrin Pesakit</span>
            </button>
          </div>
        </header>

        {toastMsg && (
          <div className="fixed bottom-5 right-5 z-50 bg-slate-900 text-white px-4 py-3 rounded-xl shadow-lg text-xs font-bold flex items-center gap-2">
            <CheckCircle2 className="w-4 h-4 text-teal-400" />
            <span>{toastMsg}</span>
          </div>
        )}

        <main className="max-w-6xl w-full mx-auto px-4 py-6 grid grid-cols-1 lg:grid-cols-12 gap-6 flex-1">
          {/* LEFT 5 COLS: REGISTER NEW PATIENT & ISSUE SEQUENTIAL QUEUE TICKET */}
          <section className="lg:col-span-5 space-y-5">
            <div className="bg-white rounded-3xl border border-slate-200 shadow-2xs p-6 space-y-4">
              <div>
                <h2 className="text-base font-extrabold text-slate-900">Daftar Pesakit & Keluarkan Tiket Giliran</h2>
                <p className="text-xs text-slate-500 mt-0.5">
                  Sistem memberikan Nombor Giliran berturutan secara automatik ({queueBoard.nextClinicNumber} untuk Klinik / {queueBoard.nextEdNumber} untuk ED).
                </p>
              </div>

              <form onSubmit={handleCounterRegisterPatient} className="space-y-3.5">
                <div>
                  <label className="block text-xs font-bold text-slate-700 mb-1">Nama Penuh Pesakit</label>
                  <input
                    type="text"
                    required
                    placeholder="cth: Encik Kamarul bin Idris"
                    value={counterForm.patientName}
                    onChange={(e) => setCounterForm({ ...counterForm, patientName: e.target.value })}
                    className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
                  />
                </div>

                <div className="grid grid-cols-2 gap-3">
                  <div>
                    <label className="block text-xs font-bold text-slate-700 mb-1">Umur</label>
                    <input
                      type="number"
                      min="0"
                      max="120"
                      required
                      placeholder="55"
                      value={counterForm.age}
                      onChange={(e) => setCounterForm({ ...counterForm, age: e.target.value })}
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
                    />
                  </div>
                  <div>
                    <label className="block text-xs font-bold text-slate-700 mb-1">Jantina</label>
                    <select
                      value={counterForm.sex}
                      onChange={(e) => setCounterForm({ ...counterForm, sex: e.target.value })}
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white"
                    >
                      <option value="Female">Perempuan</option>
                      <option value="Male">Lelaki</option>
                    </select>
                  </div>
                </div>

                <div className="grid grid-cols-2 gap-3">
                  <div>
                    <label className="block text-xs font-bold text-slate-700 mb-1">Modul / Jabatan</label>
                    <select
                      value={counterForm.module}
                      onChange={(e) => {
                        const mod = e.target.value;
                        setCounterForm({
                          ...counterForm,
                          module: mod,
                          assignedRoom: mod === 'ED' ? 'Zon Saringan Kecemasan' : 'Bilik Doktor 3'
                        });
                      }}
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white"
                    >
                      <option value="CLINIC">Klinik Perubatan</option>
                      <option value="ED">Jabatan Kecemasan (ED)</option>
                    </select>
                  </div>

                  <div>
                    <label className="block text-xs font-bold text-slate-700 mb-1">Bilik / Zon</label>
                    <input
                      type="text"
                      value={counterForm.assignedRoom}
                      onChange={(e) => setCounterForm({ ...counterForm, assignedRoom: e.target.value })}
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
                    />
                  </div>
                </div>

                <div>
                  <label className="block text-xs font-bold text-slate-700 mb-1">Bahasa Pilihan Pesakit</label>
                  <select
                    value={counterForm.language}
                    onChange={(e) => setCounterForm({ ...counterForm, language: e.target.value })}
                    className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white"
                  >
                    {Object.values(LANGUAGES).map((l) => (
                      <option key={l.code} value={l.code}>
                        {l.name} ({l.nativeName})
                      </option>
                    ))}
                  </select>
                </div>

                <button
                  type="submit"
                  className="w-full py-3.5 rounded-2xl bg-teal-700 hover:bg-teal-800 text-white font-extrabold text-sm shadow-xs"
                >
                  Jana Slip Tiket Nombor Giliran
                </button>
              </form>
            </div>

            {/* PRINTABLE SLIP TIKET GILIRAN PREVIEW */}
            {issuedCounterTicket && (
              <div className="bg-white rounded-3xl border-2 border-dashed border-teal-600 p-6 text-center space-y-3 shadow-sm">
                <div className="inline-flex items-center gap-1.5 text-xs font-extrabold uppercase text-teal-800">
                  <Printer className="w-4 h-4" />
                  <span>Slip Tiket Giliran Pesakit</span>
                </div>
                <div className="text-xs font-semibold text-slate-500">
                  {issuedCounterTicket.module === 'ED' ? 'Jabatan Kecemasan (ED)' : 'Klinik Perubatan'} •{' '}
                  {issuedCounterTicket.assignedRoom}
                </div>
                <div className="py-3 px-4 rounded-2xl bg-teal-50 border border-teal-200">
                  <div className="text-[11px] font-bold uppercase text-teal-800">
                    Nombor Giliran & Kod Masuk MediPre:
                  </div>
                  <div className="text-5xl font-mono font-extrabold tracking-widest text-teal-950 mt-1">
                    {issuedCounterTicket.queueNumber}
                  </div>
                </div>
                <div className="text-xs text-slate-600">
                  Pesakit: <strong>{issuedCounterTicket.patientName}</strong>
                </div>
                <p className="text-[11px] text-slate-500">
                  Pesakit hanya perlu menekan nombor <strong>{issuedCounterTicket.queueNumber}</strong> di skrin MediPre untuk menjawab soalan pra-temu janji.
                </p>
              </div>
            )}
          </section>

          {/* RIGHT 7 COLS: QUEUE ANNOUNCEMENT CONTROLS & NON-CLINICAL INTAKE STATUS */}
          <section className="lg:col-span-7 space-y-5">
            {/* Queue Announcement Board Controls */}
            <div className="bg-white rounded-3xl border border-slate-200 p-5 space-y-4">
              <h3 className="text-sm font-extrabold uppercase tracking-wider text-slate-700 flex items-center gap-2">
                <Megaphone className="w-4 h-4 text-teal-700" />
                <span>Kawalan Panggilan Giliran Semasa</span>
              </h3>

              <div className="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div className="p-4 rounded-2xl bg-teal-50/70 border border-teal-200 space-y-3">
                  <div className="flex items-center justify-between">
                    <span className="text-xs font-extrabold text-teal-900">KLINIK PERUBATAN</span>
                    <span className="text-xs font-semibold text-teal-700">{queueBoard.clinicCurrentRoom}</span>
                  </div>
                  <div className="text-3xl font-mono font-extrabold text-teal-950">
                    #{queueBoard.clinicCurrentNumber}
                  </div>
                  <button
                    type="button"
                    onClick={() => handleCounterCallNextSequential('CLINIC')}
                    className="w-full py-2.5 px-3 rounded-xl bg-teal-700 hover:bg-teal-800 text-white text-xs font-extrabold"
                  >
                    Panggil Giliran Klinik Seterusnya
                  </button>
                </div>

                <div className="p-4 rounded-2xl bg-amber-50/70 border border-amber-200 space-y-3">
                  <div className="flex items-center justify-between">
                    <span className="text-xs font-extrabold text-amber-900">KECEMASAN (ED)</span>
                    <span className="text-xs font-semibold text-amber-800">{queueBoard.edCurrentRoom}</span>
                  </div>
                  <div className="text-3xl font-mono font-extrabold text-amber-950">
                    #{queueBoard.edCurrentNumber}
                  </div>
                  <button
                    type="button"
                    onClick={() => handleCounterCallNextSequential('ED')}
                    className="w-full py-2.5 px-3 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-extrabold"
                  >
                    Panggil Giliran ED Seterusnya
                  </button>
                </div>
              </div>
            </div>

            {/* Intake Progress Table (STRICTLY ZERO SYMPTOMS OR CLINICAL SUMMARIES VISIBLE!) */}
            <div className="bg-white rounded-3xl border border-slate-200 overflow-hidden">
              <div className="px-5 py-4 border-b border-slate-200 flex items-center justify-between">
                <div>
                  <h3 className="text-sm font-extrabold text-slate-900">
                    Senarai Giliran & Status Pra-Temu Janji (Tanpa Maklumat Perubatan)
                  </h3>
                  <p className="text-xs text-slate-500">
                    Aduan kesihatan dan ringkasan klinikal disembunyikan sepenuhnya daripada paparan kaunter.
                  </p>
                </div>
              </div>

              <div className="divide-y divide-slate-100">
                {sessionsStore.map((s) => {
                  const intakeLabel =
                    s.status === 'READY_FOR_PATIENT'
                      ? { text: 'Belum Mula', cls: 'bg-stone-100 text-stone-700' }
                      : s.status === 'IN_PROGRESS'
                      ? { text: 'Sedang Dijawab', cls: 'bg-amber-100 text-amber-900' }
                      : s.status === 'URGENT_ESCALATION'
                      ? { text: 'PERLU PERHATIAN SEGERA', cls: 'bg-rose-600 text-white animate-pulse' }
                      : { text: 'Selesai', cls: 'bg-emerald-100 text-emerald-900' };

                  return (
                    <div
                      key={s.id}
                      className="px-5 py-3.5 flex flex-wrap items-center justify-between gap-3 hover:bg-slate-50"
                    >
                      <div className="flex items-center gap-3">
                        <span className="px-3 py-1.5 rounded-xl bg-slate-900 text-white font-mono font-extrabold text-sm">
                          #{s.queueNumber}
                        </span>
                        <div>
                          <div className="font-bold text-sm text-slate-900">{s.patientName}</div>
                          <div className="text-xs text-slate-500">
                            {s.module === 'ED' ? 'Kecemasan (ED)' : 'Klinik Perubatan'} • {s.assignedRoom}
                          </div>
                        </div>
                      </div>

                      <div className="flex items-center gap-2">
                        <span className={`px-2.5 py-1 rounded-full text-[11px] font-extrabold ${intakeLabel.cls}`}>
                          {intakeLabel.text}
                        </span>
                        <button
                          type="button"
                          onClick={() => handleCallQueueNumberToRoom(s, 'Kaunter Pendaftaran')}
                          className="px-3 py-1.5 rounded-xl bg-teal-50 hover:bg-teal-100 text-teal-900 border border-teal-200 text-xs font-extrabold"
                        >
                          Panggil #{s.queueNumber}
                        </button>
                      </div>
                    </div>
                  );
                })}
              </div>
            </div>
          </section>
        </main>
      </div>
    );
  }

  // ==========================================================================
  // RENDER 3: CLINICIAN / DOCTOR PORTAL (ID: DR-FARAH, PIN: 8899 — 100% ENGLISH)
  // ==========================================================================
  const urgentEscalationCount = sessionsStore.filter((s) => s.status === 'URGENT_ESCALATION').length;

  return (
    <div className="min-h-screen bg-slate-100 text-slate-900 flex flex-col font-sans">
      {/* ENGLISH CLINICIAN SECURITY HEADER */}
      <header className="bg-slate-900 text-white px-4 py-3 sticky top-0 z-30 shadow-md">
        <div className="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
          <div className="flex items-center gap-3">
            <div className="w-10 h-10 rounded-xl bg-teal-600 flex items-center justify-center">
              <Stethoscope className="w-5 h-5" />
            </div>
            <div>
              <div className="flex items-center gap-2">
                <h1 className="font-extrabold text-base tracking-tight">
                  MediPre Clinician Portal (English Clinical Workspace)
                </h1>
                <span className="text-[10px] font-extrabold uppercase px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-400/30">
                  DR. FARAH • RBAC Verified
                </span>
                {urgentEscalationCount > 0 && (
                  <span className="text-[10px] font-extrabold uppercase px-2.5 py-0.5 rounded-full bg-rose-600 text-white animate-pulse">
                    {urgentEscalationCount} RED-FLAG ALERT
                  </span>
                )}
              </div>
              <p className="text-xs text-slate-400">
                Live Queue Board — Clinic: <strong className="text-teal-300">#{queueBoard.clinicCurrentNumber}</strong> ({queueBoard.clinicCurrentRoom}) • ED:{' '}
                <strong className="text-amber-300">#{queueBoard.edCurrentNumber}</strong> ({queueBoard.edCurrentRoom})
              </p>
            </div>
          </div>

          <button
            type="button"
            onClick={handleStaffLogout}
            className="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-extrabold flex items-center gap-1.5"
          >
            <LogOut className="w-4 h-4" />
            <span>Lock & Exit Clinician Portal</span>
          </button>
        </div>
      </header>

      {toastMsg && (
        <div className="fixed bottom-5 right-5 z-50 bg-slate-900 text-white px-4 py-3 rounded-xl shadow-lg border border-slate-700 flex items-center gap-2 text-xs sm:text-sm font-bold">
          <CheckCircle2 className="w-4 h-4 text-teal-400 shrink-0" />
          <span>{toastMsg}</span>
        </div>
      )}

      <main className="max-w-7xl w-full mx-auto px-4 py-5 grid grid-cols-1 lg:grid-cols-12 gap-5 flex-1">
        {/* LEFT 4 COLS: QUEUE & TRIAGE SIDEBAR (RED-FLAGS FIRST, THEN QUEUE #) */}
        <aside className="lg:col-span-4 bg-white rounded-2xl border border-slate-200 shadow-2xs flex flex-col overflow-hidden">
          <div className="p-4 border-b border-slate-200 space-y-3">
            <div className="flex items-center justify-between">
              <h2 className="text-xs font-extrabold uppercase tracking-wider text-slate-700">
                Patient Queue & Triage List
              </h2>
              <span className="text-xs font-bold px-2 py-0.5 rounded-full bg-slate-100 text-slate-700">
                {sortedDoctorQueue.length} Patients
              </span>
            </div>

            <div className="grid grid-cols-3 gap-1 bg-slate-100 p-1 rounded-xl">
              {[
                { id: 'ALL', label: 'All Units' },
                { id: 'ED', label: 'MediPre ED' },
                { id: 'CLINIC', label: 'Medical Clinic' }
              ].map((tab) => (
                <button
                  key={tab.id}
                  type="button"
                  onClick={() => setDoctorModuleFilter(tab.id)}
                  className={`py-1.5 px-2 rounded-lg text-xs font-bold transition-all ${
                    doctorModuleFilter === tab.id ? 'bg-white text-slate-900 shadow-2xs' : 'text-slate-600'
                  }`}
                >
                  {tab.label}
                </button>
              ))}
            </div>
          </div>

          <div className="divide-y divide-slate-100 overflow-y-auto max-h-[75vh]">
            {sortedDoctorQueue.map((s) => {
              const isSelected = activeDoctorChart?.id === s.id;
              return (
                <button
                  key={s.id}
                  type="button"
                  onClick={() => {
                    setSelectedDoctorSessionId(s.id);
                    appendAudit(
                      'CLINICIAN_VIEW',
                      'DR. FARAH',
                      `Opened English Clinical Report for Queue #${s.queueNumber} (${s.patientName}).`
                    );
                  }}
                  className={`w-full text-left p-4 block transition-colors ${
                    isSelected
                      ? 'bg-teal-50/90 border-l-4 border-l-teal-700'
                      : s.status === 'URGENT_ESCALATION'
                      ? 'bg-rose-50/70 hover:bg-rose-100/60'
                      : 'hover:bg-slate-50'
                  }`}
                >
                  <div className="flex items-center justify-between gap-2 mb-1.5">
                    <div className="flex items-center gap-1.5">
                      <span className="px-2 py-0.5 rounded-md bg-slate-900 text-white font-mono font-extrabold text-xs">
                        #{s.queueNumber}
                      </span>
                      <span
                        className={`text-[10px] font-extrabold px-1.5 py-0.5 rounded ${
                          s.module === 'ED' ? 'bg-amber-100 text-amber-900' : 'bg-slate-200 text-slate-700'
                        }`}
                      >
                        {s.module}
                      </span>
                    </div>

                    {s.status === 'URGENT_ESCALATION' && (
                      <span className="px-2 py-0.5 rounded text-[10px] font-extrabold uppercase bg-rose-600 text-white flex items-center gap-1 animate-pulse">
                        <AlertOctagon className="w-3 h-3" /> RED FLAG
                      </span>
                    )}
                    {s.status === 'COMPLETED' && (
                      <span className="px-2 py-0.5 rounded text-[10px] font-bold uppercase bg-sky-100 text-sky-800">
                        Intake Complete
                      </span>
                    )}
                    {s.status === 'IN_PROGRESS' && (
                      <span className="px-2 py-0.5 rounded text-[10px] font-bold uppercase bg-amber-100 text-amber-800">
                        In Progress
                      </span>
                    )}
                    {s.status === 'READY_FOR_PATIENT' && (
                      <span className="px-2 py-0.5 rounded text-[10px] font-bold uppercase bg-stone-100 text-stone-600">
                        Not Started
                      </span>
                    )}
                    {s.status === 'VERIFIED' && (
                      <span className="px-2 py-0.5 rounded text-[10px] font-bold uppercase bg-emerald-100 text-emerald-800">
                        Verified
                      </span>
                    )}
                  </div>

                  <div className="font-extrabold text-sm text-slate-900">
                    {s.patientName}{' '}
                    <span className="font-normal text-slate-500">
                      ({s.age}y, {s.sex})
                    </span>
                  </div>

                  <div className="text-xs text-slate-700 mt-1 line-clamp-2 font-medium">
                    {s.clinicalSlots.presentingComplaint}
                  </div>

                  <div className="mt-2 flex items-center justify-between text-[11px] text-slate-500">
                    <span>{s.assignedRoom}</span>
                    <span>
                      Lang: <strong>{LANGUAGES[s.language]?.name}</strong>
                    </span>
                  </div>
                </button>
              );
            })}
          </div>
        </aside>

        {/* RIGHT 8 COLS: ENGLISH CLINICAL REPORT, "CALL QUEUE # TO ROOM", TRANSCRIPT & AUDIT */}
        {activeDoctorChart && (
          <section className="lg:col-span-8 space-y-4">
            {/* TOP PRIORITY FLASHING RED-FLAG BANNER */}
            {activeDoctorChart.redFlag?.triggered && (
              <div className="bg-rose-600 text-white rounded-2xl p-5 shadow-md border-2 border-rose-800 space-y-2">
                <div className="flex flex-wrap items-center justify-between gap-2">
                  <div className="flex items-center gap-2 font-extrabold text-sm uppercase tracking-wider">
                    <ShieldAlert className="w-5 h-5" />
                    <span>
                      URGENT RED-FLAG ESCALATION — QUEUE #{activeDoctorChart.queueNumber}
                    </span>
                  </div>
                  <span className="text-xs font-mono bg-rose-950/70 px-2.5 py-0.5 rounded">
                    {activeDoctorChart.redFlag.timestamp}
                  </span>
                </div>
                <div className="font-extrabold text-base">{activeDoctorChart.redFlag.category}</div>
                <p className="text-xs sm:text-sm text-rose-50">{activeDoctorChart.redFlag.reasonEN}</p>
                <div className="p-3 rounded-xl bg-rose-950/70 text-xs text-rose-100 border border-rose-400/30">
                  <strong>Original Patient Statement ({LANGUAGES[activeDoctorChart.language]?.name}):</strong> "
                  {activeDoctorChart.redFlag.triggerQuoteNative}"
                </div>
              </div>
            )}

            {/* PATIENT HEADER + REAL-TIME "CALL QUEUE # TO ROOM" BUTTON */}
            <div className="bg-white rounded-2xl border border-slate-200 shadow-2xs p-5 space-y-4">
              <div className="flex flex-col md:flex-row md:items-start justify-between gap-4">
                <div>
                  <div className="flex flex-wrap items-center gap-2">
                    <span className="px-3 py-1 rounded-lg text-sm font-mono font-extrabold bg-slate-900 text-white">
                      Queue #{activeDoctorChart.queueNumber}
                    </span>
                    <span className="px-2.5 py-1 rounded-lg text-xs font-bold bg-teal-50 text-teal-900 border border-teal-200">
                      {activeDoctorChart.assignedRoom}
                    </span>
                    <span className="text-xs px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 font-semibold">
                      Interviewed in: {LANGUAGES[activeDoctorChart.language]?.name} ({activeDoctorChart.respondentType})
                    </span>
                  </div>

                  <h2 className="text-xl font-extrabold text-slate-900 mt-2">
                    {activeDoctorChart.patientName}{' '}
                    <span className="text-sm font-normal text-slate-500">
                      • {activeDoctorChart.age} yrs • {activeDoctorChart.sex}
                    </span>
                  </h2>
                  <p className="text-xs text-slate-500 mt-0.5">
                    Previous Hospital Record: {activeDoctorChart.previousVisitInfo}
                  </p>
                </div>

                {/* Call Queue # to Room + Verification Provenance Badge */}
                <div className="flex flex-col items-start md:items-end gap-2 shrink-0">
                  <button
                    type="button"
                    onClick={() =>
                      handleCallQueueNumberToRoom(activeDoctorChart, authenticatedDoctor?.name || 'DR. FARAH')
                    }
                    className="px-4 py-2.5 rounded-xl bg-teal-700 hover:bg-teal-800 text-white text-xs font-extrabold flex items-center gap-2 shadow-xs transition-all"
                  >
                    <BellRing className="w-4 h-4" />
                    <span>
                      Call Queue #{activeDoctorChart.queueNumber} to {activeDoctorChart.assignedRoom}
                    </span>
                  </button>

                  {activeDoctorChart.status === 'VERIFIED' ? (
                    <div className="px-3 py-1.5 rounded-xl bg-emerald-50 border border-emerald-300 text-emerald-950 text-xs font-extrabold flex items-center gap-1.5">
                      <UserCheck className="w-4 h-4 text-emerald-700" />
                      <span>VERIFIED BY DR. FARAH ({activeDoctorChart.verifiedAt})</span>
                    </div>
                  ) : (
                    <div className="px-3 py-1.5 rounded-xl bg-amber-50 border border-amber-300 text-amber-950 text-xs font-extrabold flex items-center gap-1.5">
                      <AlertTriangle className="w-4 h-4 text-amber-600" />
                      <span>PATIENT-REPORTED (UNVERIFIED)</span>
                    </div>
                  )}
                </div>
              </div>

              {/* Workspace Sub-Tabs */}
              <div className="flex flex-wrap items-center justify-between gap-2 pt-3 border-t border-slate-100">
                <div className="flex flex-wrap items-center gap-2">
                  <button
                    type="button"
                    onClick={() => setDoctorTab('SUMMARY')}
                    className={`px-3.5 py-2 rounded-xl text-xs font-extrabold flex items-center gap-1.5 ${
                      doctorTab === 'SUMMARY'
                        ? 'bg-slate-900 text-white'
                        : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
                    }`}
                  >
                    <ClipboardCheck className="w-4 h-4" />
                    <span>English Clinical Report</span>
                  </button>
                  <button
                    type="button"
                    onClick={() => setDoctorTab('TRANSCRIPT')}
                    className={`px-3.5 py-2 rounded-xl text-xs font-extrabold flex items-center gap-1.5 ${
                      doctorTab === 'TRANSCRIPT'
                        ? 'bg-slate-900 text-white'
                        : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
                    }`}
                  >
                    <Languages className="w-4 h-4" />
                    <span>Verbatim + English Transcript ({activeDoctorChart.transcript.length})</span>
                  </button>
                  <button
                    type="button"
                    onClick={() => setDoctorTab('AUDIT')}
                    className={`px-3.5 py-2 rounded-xl text-xs font-extrabold flex items-center gap-1.5 ${
                      doctorTab === 'AUDIT'
                        ? 'bg-slate-900 text-white'
                        : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
                    }`}
                  >
                    <Lock className="w-4 h-4" />
                    <span>PDPA Security Audit Trail ({pdpaAuditLog.length})</span>
                  </button>
                </div>

                <button
                  type="button"
                  onClick={handleCopyEmrClinicalNote}
                  className="px-3.5 py-2 rounded-xl bg-teal-50 hover:bg-teal-100 text-teal-900 border border-teal-200 text-xs font-extrabold flex items-center gap-1.5"
                >
                  <Copy className="w-3.5 h-3.5" />
                  <span>Copy EMR Clinical Note</span>
                </button>
              </div>
            </div>

            {/* TAB 1: STRUCTURED ENGLISH CLINICAL REPORT */}
            {doctorTab === 'SUMMARY' && (
              <>
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div className="bg-white rounded-2xl border border-slate-200 p-4">
                    <div className="text-xs font-extrabold uppercase text-emerald-800 flex items-center gap-1.5 mb-2">
                      <PlusCircle className="w-4 h-4 text-emerald-600" />
                      <span>Relevant Positive Findings</span>
                    </div>
                    {activeDoctorChart.clinicalSlots.positiveFindings.length > 0 ? (
                      <div className="flex flex-wrap gap-1.5">
                        {activeDoctorChart.clinicalSlots.positiveFindings.map((p, idx) => (
                          <span
                            key={idx}
                            className="px-2.5 py-1 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-950 text-xs font-semibold"
                          >
                            + {p}
                          </span>
                        ))}
                      </div>
                    ) : (
                      <p className="text-xs text-slate-400 italic">{NOT_ASKED_TEXT}</p>
                    )}
                  </div>

                  <div className="bg-white rounded-2xl border border-slate-200 p-4">
                    <div className="text-xs font-extrabold uppercase text-slate-700 flex items-center gap-1.5 mb-2">
                      <Check className="w-4 h-4 text-slate-500" />
                      <span>Relevant Negative Findings</span>
                    </div>
                    {activeDoctorChart.clinicalSlots.negativeFindings.length > 0 ? (
                      <div className="flex flex-wrap gap-1.5">
                        {activeDoctorChart.clinicalSlots.negativeFindings.map((n, idx) => (
                          <span
                            key={idx}
                            className="px-2.5 py-1 rounded-lg bg-slate-100 border border-slate-200 text-slate-800 text-xs font-medium"
                          >
                            − {n}
                          </span>
                        ))}
                      </div>
                    ) : (
                      <p className="text-xs text-slate-400 italic">No explicit clinical negatives confirmed yet.</p>
                    )}
                  </div>

                  <div className="bg-amber-50/70 rounded-2xl border border-amber-300 p-4">
                    <div className="text-xs font-extrabold uppercase text-amber-900 flex items-center gap-1.5 mb-1.5">
                      <AlertTriangle className="w-4 h-4 text-amber-600" />
                      <span>Drug & Food Allergies</span>
                    </div>
                    <p className="text-sm font-extrabold text-amber-950">
                      {activeDoctorChart.clinicalSlots.allergies}
                    </p>
                  </div>

                  <div className="bg-rose-50/60 rounded-2xl border border-rose-200 p-4">
                    <div className="text-xs font-extrabold uppercase text-rose-900 flex items-center gap-1.5 mb-1.5">
                      <Info className="w-4 h-4 text-rose-600" />
                      <span>Missing / Unassessed Information (Zero-Hallucination)</span>
                    </div>
                    <ul className="list-disc list-inside text-xs text-rose-950 space-y-1 font-medium">
                      {activeDoctorChart.clinicalSlots.missingInformation.map((m, idx) => (
                        <li key={idx}>{m}</li>
                      ))}
                    </ul>
                  </div>
                </div>

                {/* Section-by-Section Clinical Verification */}
                <div className="bg-white rounded-2xl border border-slate-200 divide-y divide-slate-100 overflow-hidden">
                  <ClinicianVerifySection
                    title="1. Presenting Complaint"
                    verified={Boolean(activeDoctorChart.verifiedSections?.pc)}
                    onToggle={() => handleToggleVerifySection('pc')}
                  >
                    <p className="text-sm font-extrabold text-slate-900">
                      {activeDoctorChart.clinicalSlots.presentingComplaint}
                    </p>
                  </ClinicianVerifySection>

                  <ClinicianVerifySection
                    title="2. History of Presenting Complaint (HPC) & Associated Symptoms"
                    verified={Boolean(activeDoctorChart.verifiedSections?.hpc)}
                    onToggle={() => handleToggleVerifySection('hpc')}
                  >
                    <div className="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs">
                      <div>
                        <span className="font-bold text-slate-500">Onset & Duration: </span>
                        <span>{activeDoctorChart.clinicalSlots.hpcDetails.onsetAndDuration}</span>
                      </div>
                      <div>
                        <span className="font-bold text-slate-500">Location & Character: </span>
                        <span>{activeDoctorChart.clinicalSlots.hpcDetails.locationAndCharacter}</span>
                      </div>
                      <div>
                        <span className="font-bold text-slate-500">Severity: </span>
                        <span>{activeDoctorChart.clinicalSlots.hpcDetails.severity}</span>
                      </div>
                      <div>
                        <span className="font-bold text-slate-500">Triggers / Relievers: </span>
                        <span>{activeDoctorChart.clinicalSlots.hpcDetails.triggersAndRelievers}</span>
                      </div>
                      <div className="sm:col-span-2">
                        <span className="font-bold text-slate-500">Associated Symptoms: </span>
                        <span>
                          {activeDoctorChart.clinicalSlots.associatedSymptoms.length
                            ? activeDoctorChart.clinicalSlots.associatedSymptoms.join(' • ')
                            : NOT_ASKED_TEXT}
                        </span>
                      </div>
                    </div>
                  </ClinicianVerifySection>

                  <ClinicianVerifySection
                    title="3. Past Medical, Surgical & Family/Social History"
                    verified={Boolean(activeDoctorChart.verifiedSections?.pmh)}
                    onToggle={() => handleToggleVerifySection('pmh')}
                  >
                    <div className="space-y-1 text-xs">
                      <div>
                        <span className="font-bold text-slate-500">Past Medical History: </span>
                        <span>{activeDoctorChart.clinicalSlots.pastMedicalHistory}</span>
                      </div>
                      <div>
                        <span className="font-bold text-slate-500">Past Surgical History: </span>
                        <span>{activeDoctorChart.clinicalSlots.pastSurgicalHistory}</span>
                      </div>
                      <div>
                        <span className="font-bold text-slate-500">Family / Social History: </span>
                        <span>{activeDoctorChart.clinicalSlots.familySocialHistory}</span>
                      </div>
                    </div>
                  </ClinicianVerifySection>

                  <ClinicianVerifySection
                    title="4. Current Medications & OTC Remedies"
                    verified={Boolean(activeDoctorChart.verifiedSections?.meds)}
                    onToggle={() => handleToggleVerifySection('meds')}
                  >
                    <p className="text-xs font-semibold text-slate-900">
                      {activeDoctorChart.clinicalSlots.medications}
                    </p>
                  </ClinicianVerifySection>

                  <ClinicianVerifySection
                    title="5. Patient / Caregiver Main Concerns & Expectations"
                    verified={Boolean(activeDoctorChart.verifiedSections?.concerns)}
                    onToggle={() => handleToggleVerifySection('concerns')}
                  >
                    <p className="text-xs font-bold text-teal-950">
                      {activeDoctorChart.clinicalSlots.patientConcerns}
                    </p>
                  </ClinicianVerifySection>
                </div>

                {/* Doctor Clinical Notes & Full Verification Sign-Off */}
                <div className="bg-white rounded-2xl border border-slate-200 p-5 space-y-3">
                  <label className="block text-xs font-extrabold uppercase text-slate-700">
                    Clinician Examination Findings & Supplemental Notes (English)
                  </label>
                  <textarea
                    rows={3}
                    value={activeDoctorChart.doctorNotes}
                    onChange={(e) => {
                      const val = e.target.value;
                      updateSessionById(activeDoctorChart.id, (s) => ({ ...s, doctorNotes: val }));
                    }}
                    placeholder="Document physical examination findings, vital signs, working diagnosis, and management plan..."
                    className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-teal-600"
                  />

                  <div className="flex flex-wrap items-center justify-end gap-2.5">
                    <button
                      type="button"
                      onClick={handleCopyEmrClinicalNote}
                      className="px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 border border-slate-300 text-xs font-extrabold flex items-center gap-1.5"
                    >
                      <Copy className="w-4 h-4" />
                      <span>Copy EMR Clinical Note</span>
                    </button>
                    <button
                      type="button"
                      onClick={handleDoctorSignOffChart}
                      className="px-5 py-2.5 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-extrabold flex items-center gap-1.5 shadow-xs"
                    >
                      <UserCheck className="w-4 h-4" />
                      <span>Verify All Sections (VERIFIED BY DR. FARAH)</span>
                    </button>
                  </div>
                </div>
              </>
            )}

            {/* TAB 2: SIDE-BY-SIDE ORIGINAL VERBATIM TRANSCRIPT + ENGLISH TRANSLATION */}
            {doctorTab === 'TRANSCRIPT' && (
              <div className="bg-white rounded-2xl border border-slate-200 overflow-hidden">
                <div className="px-5 py-3.5 bg-slate-50 border-b border-slate-200 text-xs font-extrabold uppercase text-slate-700">
                  Original Verbatim Dialogue ({LANGUAGES[activeDoctorChart.language]?.name}) ↔ English Clinical Translation
                </div>

                {activeDoctorChart.transcript.length === 0 ? (
                  <div className="p-8 text-center text-xs text-slate-500">
                    Patient with Queue #{activeDoctorChart.queueNumber} has not started answering pre-consultation questions yet.
                  </div>
                ) : (
                  <div className="divide-y divide-slate-100">
                    {activeDoctorChart.transcript.map((turn, idx) => (
                      <div
                        key={turn.id}
                        className={`p-4 grid grid-cols-1 md:grid-cols-2 gap-4 ${
                          turn.triggeredRedFlag
                            ? 'bg-rose-50/70'
                            : turn.sender === 'patient'
                            ? 'bg-teal-50/30'
                            : 'bg-white'
                        }`}
                      >
                        <div>
                          <div className="text-[11px] font-bold uppercase text-slate-500 mb-1 flex items-center gap-2">
                            <span>
                              #{idx + 1} • {turn.sender === 'ai' ? 'MediPre Assistant' : 'Patient Verbatim'} (
                              {turn.timestamp})
                            </span>
                            {turn.edited && (
                              <span className="px-1.5 py-0.5 rounded bg-amber-100 text-amber-900">
                                Edited by Patient
                              </span>
                            )}
                          </div>
                          <p className="text-sm font-medium text-slate-900">{turn.textNative}</p>
                        </div>

                        <div className="md:border-l md:border-slate-200 md:pl-4">
                          <div className="text-[11px] font-bold uppercase text-teal-800 mb-1">
                            English Translation
                          </div>
                          <p className="text-sm text-slate-800">{turn.textEN}</p>
                        </div>
                      </div>
                    ))}
                  </div>
                )}
              </div>
            )}

            {/* TAB 3: PDPA SECURITY & QUEUE AUDIT TRAIL */}
            {doctorTab === 'AUDIT' && (
              <div className="bg-white rounded-2xl border border-slate-200 p-5 space-y-3">
                <div>
                  <h3 className="text-sm font-extrabold text-slate-900 flex items-center gap-1.5">
                    <ShieldCheck className="w-4 h-4 text-teal-700" />
                    <span>PDPA 2010 Security, Queue Ticket Login & Clinician Access Audit Log</span>
                  </h3>
                  <p className="text-xs text-slate-500">
                    Immutable record of every queue ticket login, kiosk privacy lock, red-flag escalation, queue call, and doctor chart access.
                  </p>
                </div>

                <div className="space-y-2 max-h-[55vh] overflow-y-auto">
                  {pdpaAuditLog.map((entry, idx) => (
                    <div
                      key={idx}
                      className="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs flex flex-wrap items-center justify-between gap-2"
                    >
                      <div>
                        <span className="px-2 py-0.5 rounded bg-slate-200 text-slate-800 font-mono font-bold text-[10px] mr-2">
                          {entry.role}
                        </span>
                        <strong className="text-slate-900">{entry.actor}: </strong>
                        <span className="text-slate-700">{entry.event}</span>
                      </div>
                      <span className="font-mono text-[11px] text-slate-500">{entry.time}</span>
                    </div>
                  ))}
                </div>
              </div>
            )}
          </section>
        )}
      </main>
    </div>
  );
}

// ============================================================================
// HELPER COMPONENT: CLINICIAN SECTION-BY-SECTION VERIFICATION ROW
// ============================================================================
function ClinicianVerifySection({ title, verified, onToggle, children }) {
  return (
    <div className="p-4 flex items-start justify-between gap-4 hover:bg-slate-50/70">
      <div className="space-y-1.5 flex-1">
        <div className="flex items-center gap-2">
          <h4 className="text-xs font-extrabold uppercase tracking-wider text-slate-600">{title}</h4>
          {verified && (
            <span className="px-2 py-0.5 rounded bg-emerald-50 border border-emerald-200 text-[10px] font-extrabold text-emerald-800">
              VERIFIED BY DR. FARAH
            </span>
          )}
        </div>
        <div>{children}</div>
      </div>

      <label className="flex items-center gap-1.5 cursor-pointer select-none text-xs font-bold text-slate-600 shrink-0 pt-0.5">
        <input
          type="checkbox"
          checked={verified}
          onChange={onToggle}
          className="w-4 h-4 rounded border-slate-300 text-teal-700 focus:ring-teal-600"
        />
        <span>Verify</span>
      </label>
    </div>
  );
}
