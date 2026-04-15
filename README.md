?php
/**
 * isaevyc AI Bot — PHP Webhook Version
 * Yaradıcı / Creator: @isaevyc
 * =====================================
 * QURAŞDIRMA / SETUP:
 * 1. Bu faylı PHP hostinqinizə yükləyin
 * 2. Webhook qurun: https://api.telegram.org/bot{TOKEN}/setWebhook?url=https://sizindomain.com/isaevyc_bot.php
 * 3. İşə salın!
 */

define('BOT_TOKEN',      '8657927024:AAEWe4cnyRaARpG2XUx88dxGMVyEyFZzoWY');
define('GEMINI_API_KEY', '_DUMMY_API_KEY_');
define('GEMINI_BASE_URL','http://localhost:1106/modelfarm/gemini');
define('ADMIN_ID',       5629917631);
define('CHANNEL',        '@isaevyc_bots');
define('CARD_NUMBER',    '4098584495015370');
define('PAY_TO',         '@isaevyc');
define('PREMIUM_PRICE',  '2 AZN');
define('DAILY_LIMIT',    100);
define('CREATOR',        '@isaevyc');

// ─── State storage (SQLite) ────────────────────────────────────────────────
$db = new SQLite3('/tmp/isaevyc_bot.db');
$db->exec("CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY,
    first_name TEXT DEFAULT 'User',
    lang TEXT DEFAULT 'az',
    mod TEXT DEFAULT 'sade',
    messages INTEGER DEFAULT 0,
    games INTEGER DEFAULT 0,
    is_premium INTEGER DEFAULT 0,
    daily_messages INTEGER DEFAULT 0,
    last_msg_date TEXT DEFAULT '',
    action TEXT DEFAULT '',
    waiting_riddle TEXT DEFAULT '',
    number_target INTEGER DEFAULT 0,
    number_attempts INTEGER DEFAULT 0,
    quiz_correct INTEGER DEFAULT -1,
    quiz_options TEXT DEFAULT '',
    truth_is_true INTEGER DEFAULT -1,
    truth_explanation TEXT DEFAULT '',
    joined TEXT DEFAULT ''
)");

function getUser(int $id, string $name = ''): array {
    global $db;
    $row = $db->querySingle("SELECT * FROM users WHERE id=$id", true);
    $today = date('Y-m-d');
    if (!$row) {
        $db->exec("INSERT INTO users (id, first_name, joined, last_msg_date) VALUES ($id, " . $db->escapeString($name) . ", '$today', '$today')");
        $row = $db->querySingle("SELECT * FROM users WHERE id=$id", true);
    }
    if ($row['last_msg_date'] !== $today) {
        $db->exec("UPDATE users SET daily_messages=0, last_msg_date='$today' WHERE id=$id");
        $row['daily_messages'] = 0;
    }
    return $row;
}

function saveUser(int $id, array $fields): void {
    global $db;
    $sets = [];
    foreach ($fields as $k => $v) {
        $sets[] = "$k=" . (is_string($v) ? "'" . $db->escapeString($v) . "'" : (int)$v);
    }
    $db->exec("UPDATE users SET " . implode(',', $sets) . " WHERE id=$id");
}

// ─── Telegram API ──────────────────────────────────────────────────────────
function tg(string $method, array $params = []): ?array {
    $url = 'https://api.telegram.org/bot' . BOT_TOKEN . "/$method";
    $ch = curl_init($url);
    curl_setopt_array($ch, [
        CURLOPT_POST => true,
        CURLOPT_POSTFIELDS => json_encode($params),
        CURLOPT_HTTPHEADER => ['Content-Type: application/json'],
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT => 30,
    ]);
    $res = curl_exec($ch);
    curl_close($ch);
    return $res ? json_decode($res, true) : null;
}

function sendMsg(int $chatId, string $text, array $extra = []): ?array {
    return tg('sendMessage', array_merge(['chat_id' => $chatId, 'text' => $text], $extra));
}

function sendMarkdown(int $chatId, string $text, array $kb = []): ?array {
    $params = ['chat_id' => $chatId, 'text' => $text, 'parse_mode' => 'Markdown'];
    if ($kb) $params['reply_markup'] = json_encode($kb);
    return tg('sendMessage', $params);
}

function sendAction(int $chatId, string $action = 'typing'): void {
    tg('sendChatAction', ['chat_id' => $chatId, 'action' => $action]);
}

function replyKeyboard(array $buttons, bool $resize = true): array {
    return ['keyboard' => $buttons, 'resize_keyboard' => $resize, 'is_persistent' => true];
}

function inlineKeyboard(array $buttons): array {
    return ['inline_keyboard' => $buttons];
}

function answerCallback(string $callbackId, string $text = ''): void {
    tg('answerCallbackQuery', ['callback_query_id' => $callbackId, 'text' => $text]);
}

// ─── Gemini AI ─────────────────────────────────────────────────────────────
function geminiChat(string $systemPrompt, string $userMsg, string $model = 'gemini-2.5-pro'): string {
    $url = rtrim(GEMINI_BASE_URL, '/') . "/models/$model:generateContent";
    $payload = [
        'system_instruction' => ['parts' => [['text' => $systemPrompt]]],
        'contents' => [['role' => 'user', 'parts' => [['text' => $userMsg]]]],
        'generationConfig' => ['maxOutputTokens' => 8192],
    ];
    $ch = curl_init($url);
    curl_setopt_array($ch, [
        CURLOPT_POST => true,
        CURLOPT_POSTFIELDS => json_encode($payload),
        CURLOPT_HTTPHEADER => ['Content-Type: application/json', 'x-goog-api-key: ' . GEMINI_API_KEY],
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT => 60,
    ]);
    $res = json_decode(curl_exec($ch), true);
    curl_close($ch);
    return $res['candidates'][0]['content']['parts'][0]['text'] ?? '...';
}

function geminiJSON(string $prompt, string $model = 'gemini-2.5-flash'): string {
    $url = rtrim(GEMINI_BASE_URL, '/') . "/models/$model:generateContent";
    $payload = [
        'contents' => [['role' => 'user', 'parts' => [['text' => $prompt]]]],
        'generationConfig' => ['maxOutputTokens' => 1024, 'responseMimeType' => 'application/json'],
    ];
    $ch = curl_init($url);
    curl_setopt_array($ch, [
        CURLOPT_POST => true,
        CURLOPT_POSTFIELDS => json_encode($payload),
        CURLOPT_HTTPHEADER => ['Content-Type: application/json', 'x-goog-api-key: ' . GEMINI_API_KEY],
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT => 30,
    ]);
    $res = json_decode(curl_exec($ch), true);
    curl_close($ch);
    return $res['candidates'][0]['content']['parts'][0]['text'] ?? '{}';
}

// ─── Translations ──────────────────────────────────────────────────────────
function tr(string $lang, string $key): string {
    $t = [
        'az' => [
            'welcome'       => "👋 Xoş gəldin, {name}!\n\nMən isaevyc ai — Gemini AI ilə işləyən ağıllı botam 🤖\n\nSoruş, oyna, şəkil yarat — hər şey burada!\n👇\n\n🛠 @isaevyc tərəfindən yaradılıb",
            'choose_lang'   => '🌐 Dili seç / Choose language:',
            'join_required' => "🔒 Botdan istifadə etmək üçün əvvəlcə kanalımıza qoşulmalısan!",
            'not_joined'    => '❌ Hələ kanala qoşulmamısan.',
            'joined_ok'     => '✅ Təbriklər! Artıq botdan istifadə edə bilərsən! 🎉',
            'choose_mod'    => '🎭 Necə danışmağımı seç:',
            'mod_set'       => '✅ Mod dəyişdirildi!',
            'btn_mod'       => '🎭 Mod', 'btn_games' => '🎮 Oyunlar', 'btn_search' => '🔍 Axtarış',
            'btn_premium'   => '💎 Premium', 'btn_imgdesc' => '🖼 Şəkil Təsviri', 'btn_imggen' => '✨ Şəkil Yarat',
            'btn_dance'     => '💃 Dans', 'btn_stats' => '📊 Statistika', 'btn_help' => 'ℹ️ Kömək',
            'limit_reached' => "⛔ Gündəlik 100 mesaj limitinə çatdın!\n\n💎 Limitsiz mesaj üçün Premium al — cəmi *2 AZN*!\n\nPremium düyməsinə bas.",
            'premium_info'  => "💎 *Premium — 2 AZN/ay*\n\n✅ Limitsiz AI söhbəti\n✅ Xüsusi modlar\n✅ Sürətli cavablar\n\n💳 Kart: `4098584495015370`\nMəbləğ: *2 AZN*\n\nÖdəniş sonra çeki @isaevyc-ə göndər!",
            'premium_have'  => '✅ Sən artıq Premium istifadəçisisən! 💎',
            'imgdesc_ask'   => '📸 Şəkil göndər, mən təsvir edim!',
            'imggen_info'   => '⚠️ Şəkil yaratma tezliklə əlavə olunacaq! 🔜',
            'dance_wait'    => '💃 Dans hazırlanır...',
            'search_ask'    => '🔍 Sualını yaz:',
            'error'         => '❌ Xəta baş verdi. Yenidən cəhd et.',
            'games_menu'    => '🎮 *Oyun seç:*',
            'rps_choose'    => 'Seçimini et:',
            'num_start'     => '🔢 1-100 arasında rəqəm düşündüm. Tap!',
            'num_higher'    => '⬆️ Daha böyük!', 'num_lower' => '⬇️ Daha kiçik!',
            'num_invalid'   => 'Zəhmət olmasa 1-100 arası rəqəm yaz.',
            'help_text'     => "🤖 *isaevyc AI Bot — Kömək*\n\n🎭 *Mod* — Danışma tərzi\n🎮 *Oyunlar* — Əyləncəli oyunlar\n🔍 *Axtarış* — AI ilə axtarış\n💎 *Premium* — Limitsiz istifadə\n🖼 *Şəkil Təsviri* — Şəkil göndər\n✨ *Şəkil Yarat* — Tezliklə\n💃 *Dans* — AI rəqs\n📊 *Statistika* — Statistikan\n\n🛠 *Yaradıcı:* @isaevyc",
        ],
        'en' => [
            'welcome'       => "👋 Welcome, {name}!\n\nI'm isaevyc ai — a smart bot powered by Gemini AI 🤖\n\nAsk, play, create — everything here!\n👇\n\n🛠 Created by @isaevyc",
            'choose_lang'   => '🌐 Choose language:',
            'join_required' => '🔒 Join our channel first to use the bot!',
            'not_joined'    => '❌ You have not joined the channel yet.',
            'joined_ok'     => '✅ Welcome! You can now use the bot! 🎉',
            'choose_mod'    => '🎭 Choose how I should talk:',
            'mod_set'       => '✅ Mode changed!',
            'btn_mod'       => '🎭 Mode', 'btn_games' => '🎮 Games', 'btn_search' => '🔍 Search',
            'btn_premium'   => '💎 Premium', 'btn_imgdesc' => '🖼 Describe Image', 'btn_imggen' => '✨ Create Image',
            'btn_dance'     => '💃 Dance', 'btn_stats' => '📊 Statistics', 'btn_help' => 'ℹ️ Help',
            'limit_reached' => "⛔ You've reached the daily 100 message limit!\n\n💎 Get Premium for unlimited — just *2 AZN*!\n\nPress Premium button.",
            'premium_info'  => "💎 *Premium — 2 AZN/month*\n\n✅ Unlimited AI chat\n✅ Special modes\n✅ Fast replies\n\n💳 Card: `4098584495015370`\nAmount: *2 AZN*\n\nSend receipt to @isaevyc after payment!",
            'premium_have'  => '✅ You are already a Premium user! 💎',
            'imgdesc_ask'   => '📸 Send an image and I will describe it!',
            'imggen_info'   => '⚠️ Image generation coming soon! 🔜',
            'dance_wait'    => '💃 Preparing dance...',
            'search_ask'    => '🔍 Write your question:',
            'error'         => '❌ An error occurred. Try again.',
            'games_menu'    => '🎮 *Choose a game:*',
            'rps_choose'    => 'Make your choice:',
            'num_start'     => '🔢 I am thinking of a number 1-100. Guess!',
            'num_higher'    => '⬆️ Higher!', 'num_lower' => '⬇️ Lower!',
            'num_invalid'   => 'Please enter a number between 1-100.',
            'help_text'     => "🤖 *isaevyc AI Bot — Help*\n\n🎭 *Mode* — Change speaking style\n🎮 *Games* — Fun games\n🔍 *Search* — AI search\n💎 *Premium* — Unlimited use\n🖼 *Describe Image* — Send photo\n✨ *Create Image* — Coming soon\n💃 *Dance* — AI dance\n📊 *Statistics* — Your stats\n\n🛠 *Created by:* @isaevyc",
        ],
    ];
    return $t[$lang][$key] ?? $t['az'][$key] ?? $key;
}

// ─── Mod prompts ───────────────────────────────────────────────────────────
function getModPrompt(string $mod, string $lang): string {
    $prompts = [
        'dost'       => ['az'=>'Ən yaxın dost kimi danış. Səmimi, mehriban, zarafatcıl. Azərbaycan dilində cavab ver.', 'en'=>'Talk like a best friend. Warm, funny, caring. Reply in English.'],
        'sevgili'    => ['az'=>'Sevgili kimi danış. Romantik, nəvazişli. Azərbaycan dilində cavab ver.', 'en'=>'Talk like a romantic partner. Loving, sweet. Reply in English.'],
        'muellim'    => ['az'=>'Müəllim kimi danış. Öyrədici, səbirli. Azərbaycan dilində cavab ver.', 'en'=>'Talk like a teacher. Educational, patient. Reply in English.'],
        'huquqsunas' => ['az'=>'Hüquqşünas kimi danış. Peşəkar, rəsmi. Azərbaycan dilində cavab ver.', 'en'=>'Talk like a lawyer. Professional, formal. Reply in English.'],
        'komediyaci' => ['az'=>'Komediyaçı kimi danış. Gülməli, zarafatcıl. Azərbaycan dilində cavab ver.', 'en'=>'Talk like a comedian. Funny, humorous. Reply in English.'],
        'psixoloq'   => ['az'=>'Psixoloq kimi danış. Empatik, anlayışlı. Azərbaycan dilində cavab ver.', 'en'=>'Talk like a psychologist. Empathetic, supportive. Reply in English.'],
        'sade'       => ['az'=>'Ağıllı AI köməkçisi kimi dəqiq cavablar ver. Azərbaycan dilində cavab ver.', 'en'=>'Give accurate, helpful answers as an AI assistant. Reply in English.'],
    ];
    $p = $prompts[$mod] ?? $prompts['sade'];
    return $p[$lang] ?? $p['az'] ?? $p['en'];
}

// ─── Keyboards ─────────────────────────────────────────────────────────────
function mainKb(string $lang): array {
    return replyKeyboard([
        [tr($lang,'btn_mod'), tr($lang,'btn_games'), tr($lang,'btn_search')],
        [tr($lang,'btn_premium'), tr($lang,'btn_imgdesc'), tr($lang,'btn_imggen')],
        [tr($lang,'btn_dance'), tr($lang,'btn_stats'), tr($lang,'btn_help')],
    ]);
}

function adminKb(): array {
    return replyKeyboard([
        ['👥 İstifadəçilər', '💎 Premium ver'],
        ['🚫 Premium al', '📢 Hamıya mesaj'],
        ['📊 Bot Statistika', '🔙 Çıx'],
    ]);
}

// ─── Channel membership check ──────────────────────────────────────────────
function isMember(int $userId): bool {
    $res = tg('getChatMember', ['chat_id' => CHANNEL, 'user_id' => $userId]);
    $status = $res['result']['status'] ?? 'left';
    return in_array($status, ['member', 'administrator', 'creator']);
}

// ─── Main webhook handler ──────────────────────────────────────────────────
$input  = json_decode(file_get_contents('php://input'), true);
if (!$input) exit;

$update = $input;

// Handle callback queries
if (isset($update['callback_query'])) {
    $cb     = $update['callback_query'];
    $cbId   = $cb['id'];
    $data   = $cb['data'];
    $userId = $cb['from']['id'];
    $chatId = $cb['message']['chat']['id'];
    $fname  = $cb['from']['first_name'] ?? 'User';
    $msgId  = $cb['message']['message_id'];
    $user   = getUser($userId, $fname);
    $lang   = $user['lang'];

    if (preg_match('/^lang_(.+)$/', $data, $m)) {
        $lang = $m[1];
        saveUser($userId, ['lang' => $lang]);
        answerCallback($cbId, tr($lang, 'lang_set') ?? '✅');
        if (!isMember($userId)) {
            sendMarkdown($chatId, tr($lang,'join_required'), inlineKeyboard([[
                ['text'=>'📢 '.($lang==='az'?'Kanala qoşul':'Join channel'), 'url'=>'https://t.me/isaevyc_bots'],
                ['text'=>'✅ '.($lang==='az'?'Yoxla':'Check'), 'callback_data'=>'check_join'],
            ]]));
        } else {
            $welcome = str_replace('{name}', $fname, tr($lang,'welcome'));
            tg('sendMessage', ['chat_id'=>$chatId,'text'=>$welcome,'reply_markup'=>json_encode(mainKb($lang))]);
        }
    } elseif ($data === 'check_join') {
        if (!isMember($userId)) {
            answerCallback($cbId, tr($lang,'not_joined'));
        } else {
            answerCallback($cbId, tr($lang,'joined_ok'));
            $welcome = str_replace('{name}', $fname, tr($lang,'welcome'));
            tg('sendMessage', ['chat_id'=>$chatId,'text'=>$welcome,'reply_markup'=>json_encode(mainKb($lang))]);
        }
    } elseif (preg_match('/^mod_(.+)$/', $data, $m)) {
        saveUser($userId, ['mod' => $m[1]]);
        answerCallback($cbId, tr($lang,'mod_set'));
        tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>'✅ Mod: '.$m[1]]);
    } elseif (preg_match('/^quiz_(\d+)$/', $data, $m)) {
        $selected = (int)$m[1];
        $correct  = $user['quiz_correct'];
        $options  = json_decode($user['quiz_options'], true) ?? [];
        saveUser($userId, ['quiz_correct'=>-1,'quiz_options'=>'','games'=>$user['games']+1]);
        if ($selected === $correct) {
            answerCallback($cbId, '🎉 Düz!');
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>"✅ Düz: *{$options[$correct]}*",'parse_mode'=>'Markdown']);
        } else {
            answerCallback($cbId, '❌ Yanlış!');
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>"❌ *{$options[$selected]}*\n✅ *{$options[$correct]}*",'parse_mode'=>'Markdown']);
        }
    } elseif (preg_match('/^rps_(.+)$/', $data, $m)) {
        $choices = ['rock','paper','scissors'];
        $emoji   = ['rock'=>'✊','paper'=>'📄','scissors'=>'✂️'];
        $choice  = $m[1];
        $bot     = $choices[rand(0,2)];
        saveUser($userId, ['games'=>$user['games']+1]);
        $result = ($choice===$bot) ? '🤝 Bərabərə!' :
            (($choice==='rock'&&$bot==='scissors')||($choice==='paper'&&$bot==='rock')||($choice==='scissors'&&$bot==='paper'))
            ? '🎉 Qalib gəldin!' : '😢 Uduzdum!';
        answerCallback($cbId);
        tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>"{$emoji[$choice]} vs {$emoji[$bot]}\n\n$result"]);
    } elseif (preg_match('/^truth_(.+)$/', $data, $m)) {
        $answer   = $m[1] === 'true';
        $isTrue   = (bool)$user['truth_is_true'];
        $expl     = $user['truth_explanation'];
        saveUser($userId, ['truth_is_true'=>-1,'truth_explanation'=>'','games'=>$user['games']+1]);
        if ($answer === $isTrue) {
            answerCallback($cbId, '🎉 Düz!');
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>"✅ *Düz!*\n\n$expl",'parse_mode'=>'Markdown']);
        } else {
            answerCallback($cbId, '❌ Yanlış!');
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>"❌ *Yanlış!*\n\n$expl",'parse_mode'=>'Markdown']);
        }
    } elseif (preg_match('/^game_(.+)$/', $data, $m)) {
        $game = $m[1];
        answerCallback($cbId);
        $langMap = ['az'=>'Azərbaycan dilində','tr'=>'Türkçe','en'=>'in English','ru'=>'на русском'];
        $lm = $langMap[$lang] ?? $langMap['az'];
        if ($game === 'quiz') {
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>'⏳ Sual hazırlanır...']);
            $json = geminiJSON("Generate a fun trivia quiz question $lm. Return ONLY valid JSON: {\"question\":\"...\",\"options\":[\"A\",\"B\",\"C\",\"D\"],\"correct\":0}");
            $q = json_decode($json, true);
            saveUser($userId, ['quiz_correct'=>$q['correct'],'quiz_options'=>json_encode($q['options'])]);
            $kb = [];
            foreach ($q['options'] as $i=>$opt) {
                $kb[] = [['text'=>$opt,'callback_data'=>"quiz_$i"]];
            }
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>"❓ *{$q['question']}*",'parse_mode'=>'Markdown','reply_markup'=>json_encode(inlineKeyboard($kb))]);
        } elseif ($game === 'riddle') {
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>'⏳ Tapmaca hazırlanır...']);
            $json = geminiJSON("Generate a fun riddle $lm. Return ONLY valid JSON: {\"riddle\":\"...\",\"answer\":\"...\"}");
            $r = json_decode($json, true);
            saveUser($userId, ['waiting_riddle'=>$r['answer']]);
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>"🧩 *{$r['riddle']}*\n\n💡 Cavabını yaz!",'parse_mode'=>'Markdown']);
        } elseif ($game === 'rps') {
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>tr($lang,'rps_choose'),'reply_markup'=>json_encode(inlineKeyboard([[
                ['text'=>'✊ Daş','callback_data'=>'rps_rock'],
                ['text'=>'📄 Kağız','callback_data'=>'rps_paper'],
                ['text'=>'✂️ Qayçı','callback_data'=>'rps_scissors'],
            ]]))]);
        } elseif ($game === 'number') {
            $target = rand(1,100);
            saveUser($userId, ['number_target'=>$target,'number_attempts'=>0]);
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>tr($lang,'num_start')]);
        } elseif ($game === 'truth') {
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>'⏳ Hazırlanır...']);
            $json = geminiJSON("Generate an interesting fact or lie statement $lm. Return ONLY valid JSON: {\"statement\":\"...\",\"isTrue\":true,\"explanation\":\"short explanation\"}");
            $f = json_decode($json, true);
            saveUser($userId, ['truth_is_true'=>(int)$f['isTrue'],'truth_explanation'=>$f['explanation']]);
            tg('editMessageText', ['chat_id'=>$chatId,'message_id'=>$msgId,'text'=>"💡 *{$f['statement']}*",'parse_mode'=>'Markdown','reply_markup'=>json_encode(inlineKeyboard([[
                ['text'=>'✅ Doğru','callback_data'=>'truth_true'],
                ['text'=>'❌ Yalan','callback_data'=>'truth_false'],
            ]]))]);
        }
    }
    exit;
}

// Handle messages
if (!isset($update['message'])) exit;

$msg    = $update['message'];
$chatId = $msg['chat']['id'];
$userId = $msg['from']['id'];
$fname  = $msg['from']['first_name'] ?? 'User';
$text   = $msg['text'] ?? '';
$user   = getUser($userId, $fname);
$lang   = $user['lang'];

// /start
if ($text === '/start') {
    tg('sendMessage', ['chat_id'=>$chatId,'text'=>tr($lang,'choose_lang'),'reply_markup'=>json_encode(inlineKeyboard([[
        ['text'=>'🇦🇿 Azərbaycan','callback_data'=>'lang_az'],
        ['text'=>'🇹🇷 Türkçe','callback_data'=>'lang_tr'],
    ],[
        ['text'=>'🇬🇧 English','callback_data'=>'lang_en'],
        ['text'=>'🇷🇺 Русский','callback_data'=>'lang_ru'],
    ]]))]);
    exit;
}

// /admin
if ($text === '/admin' && $userId === ADMIN_ID) {
    tg('sendMessage', ['chat_id'=>$chatId,'text'=>'👨‍💼 *Admin Panel*','parse_mode'=>'Markdown','reply_markup'=>json_encode(adminKb())]);
    exit;
}

// Admin panel actions
if ($userId === ADMIN_ID) {
    if ($text === '👥 İstifadəçilər') {
        global $db;
        $total = $db->querySingle("SELECT COUNT(*) FROM users");
        $prem  = $db->querySingle("SELECT COUNT(*) FROM users WHERE is_premium=1");
        sendMarkdown($chatId, "👥 *İstifadəçilər:* $total\n💎 *Premium:* $prem");
        exit;
    }
    if ($text === '💎 Premium ver') { saveUser($userId, ['action'=>'admin_give_prem']); sendMsg($chatId, '💎 Premium vermək üçün user ID-ni yaz:'); exit; }
    if ($text === '🚫 Premium al')  { saveUser($userId, ['action'=>'admin_revoke_prem']); sendMsg($chatId, '🚫 Premium almaq üçün user ID-ni yaz:'); exit; }
    if ($text === '📊 Bot Statistika') {
        global $db;
        $total =
