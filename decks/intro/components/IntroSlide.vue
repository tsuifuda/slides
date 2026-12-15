<script setup>
import { computed } from 'vue'
import mascotUrl from '../assets/mascot.webp?url'
import qrUrl from '../assets/github-qr.png?url'

const props = defineProps({ page: String, language: { type: String, default: 'en' } })
const ja = computed(() => props.language === 'ja')
const t = (en, jp) => ja.value ? jp : en
const pages = ['cover', 'inbox', 'copy', 'pair', 'integrate', 'demo', 'name', 'close']
const index = computed(() => String(pages.indexOf(props.page) + 1).padStart(2, '0'))
const inquiries = computed(() => [
  [t('Delivery estimate', 'お届け予定'), t('Dec 12', '12月12日'), t('Open', '未対応')],
  [t('Gift wrapping', 'ギフト包装'), t('Dec 11', '12月11日'), t('Pending', '対応中')],
  [t('Order change', '注文内容の変更'), t('Dec 11', '12月11日'), t('Resolved', '対応済み')],
])
const github = 'https://github.com/tsuifuda'
const demo = 'https://demo.tsuifuda.batako.net/'
</script>

<template>
  <section class="deck" :class="[page, { ja }]" :lang="language">
    <header class="deck-head">
      <span class="brand"><span class="mark" aria-hidden="true"><i></i><i></i></span>Tsuifuda <span>Passkey Vault</span></span>
      <span class="edition">{{ t('PRODUCT INTRODUCTION', 'プロダクト紹介') }}</span>
    </header>
    <div v-if="page === 'cover'" class="cover-type">
      <template v-if="ja">
        <h1>いつもの作業はそのまま。<br /><em>見せたい相手にだけ、<br />見せたい情報を。</em></h1>
      </template>
      <h1 v-else>Protect what’s private.<br /><em>Work as usual.</em></h1>
      <p v-if="ja">いつものデータベースで、<br />守りたい項目だけを暗号化。</p>
      <p v-else>Encrypt selected fields in your existing database.</p>
    </div>
    <div v-if="page === 'cover'" class="hero-tally" aria-hidden="true">
      <div class="wood one"><span class="seal left"></span><b>対</b></div><div class="wood two"><span class="seal right"></span><b>札</b></div>
    </div>

    <template v-if="page === 'inbox'">
      <div class="split-copy">
        <h2 v-if="ja">いつもの一覧。<br /><em>見せる情報は選べる。</em></h2>
        <h2 v-else>Same inbox.<br /><em>Different access.</em></h2>
        <p v-if="ja">受付日と対応状況は、いつもどおり。<br />氏名と返信先を開けるのは、<br />許可された担当者だけです。</p>
        <p v-else>Keep dates and statuses visible to the team.<br />Only approved staff can view<br />customer names and reply emails.</p>
      </div>
      <figure class="sample-inquiry" :aria-label="t('Illustrative inquiry detail','問い合わせ詳細のイメージ')">
        <figcaption><small>{{ t('SUPPORT DESK','問い合わせ管理') }}</small><div>{{ t('Order change','注文内容の変更') }}<span>#1042</span></div></figcaption>
        <div class="field-set">
          <strong>{{ t('Visible to the team','チームが使う項目') }}</strong>
          <div><span>{{ t('Received','受付日') }}</span><b>{{ t('Dec 12','12月12日') }}</b></div>
          <div><span>{{ t('Status','対応状況') }}</span><b>{{ t('Open','未対応') }}</b></div>
        </div>
        <div class="field-set confidential">
          <strong>{{ t('Protected details','保護された項目') }}</strong>
          <div><span>{{ t('Name','氏名') }}</span><b>••••••</b></div>
          <div><span>{{ t('Reply email','返信先メール') }}</span><b>••••••</b></div>
          <span class="passkey-chip">{{ t('Open with a passkey','パスキーで開く') }}</span>
        </div>
        <span class="example-note">{{ t('Illustrative screen','画面イメージ') }}</span>
      </figure>
    </template>

    <template v-if="page === 'copy'">
      <div class="copy-head">
        <h2 v-if="ja">DBのコピーだけでは、<em>読めない。</em></h2>
        <h2 v-else>A database copy <em>isn’t enough.</em></h2>
        <p>{{ t('A leaked copy alone can’t reveal the fields you encrypt with Tsuifuda.', '流出したコピーだけでは、対札で暗号化した項目は読めません。') }}</p>
      </div>
      <figure class="storage-sample">
        <figcaption class="storage-title"><span class="stamp" aria-hidden="true">{{ t('DB','蔵') }}</span><strong>{{ t('What the database stores','データベースに保存される内容') }}</strong><span class="storage-id">{{ t('EXAMPLE RECORD','保存イメージ') }} #1042</span></figcaption>
        <div class="storage-columns">
          <div class="storage-cell"><span>{{ t('Status','対応状況') }}</span><strong>{{ t('Open','未対応') }}</strong><small>{{ t('Plaintext','平文') }}</small></div>
          <div class="storage-encrypted">
            <div class="storage-cell"><span>{{ t('Name','氏名') }}</span><strong>8f2a9e…</strong><small>{{ t('Ciphertext','暗号文') }}</small></div>
            <div class="storage-cell"><span>{{ t('Reply email','返信先メール') }}</span><strong>bz72d1…</strong><small>{{ t('Ciphertext','暗号文') }}</small></div>
          </div>
        </div>
      </figure>
    </template>

    <template v-if="page === 'pair'">
      <div class="pair-head">
        <h2 v-if="ja">二つがそろって、<em>はじめて開く。</em></h2>
        <h2 v-else>It takes <em>both.</em></h2>
        <p v-if="ja">パスキーで認証した端末と、復号を助けるサーバー（Relay）が協力します。<br />どちらか一方だけでは、暗号化された情報は読めません。</p>
        <p v-else>The device authenticates with a passkey. A server called Relay helps it decrypt.<br />Neither can read the encrypted data alone.</p>
      </div>
      <div class="diagram">
        <div class="diagram-token wood one"><span class="seal left" aria-hidden="true"></span>
          <small>{{ t('01  DEVICE','01  端末') }}</small>
          <strong>{{ t('Passkey','パスキー') }}</strong>
          <span>{{ t('Unlocks the device’s share.','端末側の持ち分を開く。') }}</span>
        </div>
        <div class="diagram-token wood two"><span class="seal right" aria-hidden="true"></span>
          <small>{{ t('02  SERVER','02  サーバー') }}</small>
          <strong>Relay</strong>
          <span v-if="ja">アプリとは別に動き、<br />許可された端末の復号を助ける。</span>
          <span v-else>Runs separately from the app.<br />Helps approved devices decrypt.</span>
        </div>
        <div class="browser-note">{{ t('The browser decrypts and displays the protected fields.', '復号した項目は、ブラウザで表示します。') }}</div>
      </div>
    </template>

    <template v-if="page === 'integrate'">
      <div class="integration-head">
        <h2 v-if="ja">既存のアプリに、<br /><em>項目ごとの保護を。</em></h2>
        <h2 v-else>Keep your app.<br /><em>Protect the fields<br />that matter.</em></h2>
      </div>
      <div class="integration-notes">
        <div>
          <strong>{{ t('Integrate with the SDK', 'SDKで組み込む') }}</strong>
          <p v-if="ja">保存前の暗号化と、ブラウザでの復号を<br />アプリに組み込めます。</p>
          <p v-else>Use the open-source JavaScript SDK<br />to encrypt data before saving<br />and decrypt it in the browser.</p>
        </div>
        <div>
          <strong>{{ t('Using Drizzle? Try the plugin.', 'Drizzleなら、プラグインで手軽に') }}</strong>
          <p v-if="ja">暗号化する項目を設定し、<br />保存済みのデータも移行できます。</p>
          <p v-else>Configure which fields to encrypt<br />and migrate existing records.</p>
          <span class="integration-support">{{ t('Plugin support: SQLite and Cloudflare D1', 'プラグインの対応DB：SQLite / Cloudflare D1') }}</span>
        </div>
      </div>
    </template>

    <template v-if="page === 'demo'">
      <div class="split-copy">
        <h2 v-if="ja">パスキーで、<br /><em>保護項目を開く。</em></h2>
        <h2 v-else>Open an inquiry.<br /><em>With a passkey.</em></h2>
        <p v-if="ja">架空の問い合わせを1件選び、<br />パスキーで氏名と返信先を開きます。</p>
        <p v-else>Pick a sample inquiry to reveal<br />the customer’s name and reply email.</p>
        <a class="inline-link" :href="demo">demo.tsuifuda.batako.net <span aria-hidden="true">↗</span></a>
      </div>
      <figure class="sample-inquiry sample-list" :aria-label="t('Illustrative support inbox','問い合わせ一覧のイメージ')">
        <figcaption><small>{{ t('FICTIONAL SUPPORT DESK','架空のサポート窓口') }}</small><div>{{ t('Inquiries','問い合わせ一覧') }}</div></figcaption>
        <table><thead><tr><th>{{ t('Request','問い合わせ') }}</th><th>{{ t('Received','受付日') }}</th><th>{{ t('Status','対応状況') }}</th></tr></thead>
        <tbody><tr v-for="[subject,date,status] in inquiries" :key="subject"><th scope="row">{{ subject }}</th><td>{{ date }}</td><td>{{ status }}</td></tr></tbody></table>
        <div class="list-bottom">{{ t('Open an inquiry to see which fields are protected.','問い合わせを開くと、保護された項目を確認できます。') }}</div>
      </figure>
      <p class="demo-note" v-if="ja">デモは架空データと簡易版のRelayを使います。<br />本番運用の構成とは異なります。</p>
      <p class="demo-note" v-else>The demo uses fictional data and a simplified Relay.<br />It doesn’t show a production setup.</p>
    </template>

    <template v-if="page === 'name'">
      <div class="name-copy">
        <div class="name-glyph">対札</div>
        <h2>{{ t('Why Tsuifuda?', 'なぜ「対札」？') }}</h2>
        <p v-if="ja">対になる二枚の札。<br />片方だけでは開きません。</p>
        <p v-else>Two matching tokens.<br />One alone is not enough.</p>
      </div>
      <figure class="mascot-frame">
        <img class="mascot" :src="mascotUrl" :alt="t('Two komainu guardians hold a pair of wooden tokens with a shared red seal.','阿吽の狛犬が、朱印を合わせた二枚の札を持っている。')" />
      </figure>
    </template>

    <template v-if="page === 'close'">
      <div class="close-copy">
        <h2 v-if="ja">対札を、<br /><em>GitHubで見る。</em></h2>
        <h2 v-else>Explore Tsuifuda<br /><em>on GitHub.</em></h2>
        <a class="github-url" :href="github">github.com/tsuifuda <span aria-hidden="true">↗</span></a>
        <p>{{ t('Source code, setup guides and examples.', 'ソースコード、導入手順、サンプルを公開しています。') }}</p>
      </div>
      <a :href="github" class="qr" :aria-label="t('Open the Tsuifuda GitHub organization','対札のGitHubを開く')"><img :src="qrUrl" alt="" /><span>GITHUB</span></a>
      <p class="security-note" v-if="ja">実験的なベータ版で、独立したセキュリティ監査は未実施です。<br />実データを扱う前に、GitHubでセキュリティ上の前提をご確認ください。</p>
      <p class="security-note" v-else>Experimental beta. No independent security audit.<br />Read the documented security assumptions before using it with real data.</p>
    </template>

    <footer class="edition-footer"><span>{{ t('TSUIFUDA PASSKEY VAULT', '対札  /  TSUIFUDA PASSKEY VAULT') }}</span><span>{{ index }} / 08</span></footer>
  </section>
</template>

<style scoped>
.deck{
  --ink:#29261f;--accent:#9b3826;--secondary:#5e5345;--dim:#655947;--hair:#cfbfa8;
  position:absolute;inset:0;overflow:hidden;isolation:isolate;color:var(--ink);
  background:radial-gradient(ellipse at 86% 61%,#f1ddbd 0%,transparent 62%),#faf2e7;
  font-family:-apple-system,BlinkMacSystemFont,"Helvetica Neue","Hiragino Sans","Yu Gothic",Arial,sans-serif;box-sizing:border-box;
}
.deck::before{content:'';position:absolute;z-index:-1;inset:0;pointer-events:none;background:repeating-linear-gradient(166deg,#67401b07 0,#67401b07 1px,transparent 1px,transparent 7px)}
.deck *{box-sizing:border-box}
.deck h1,.deck h2,.deck p,.deck figure{margin:0}
.deck h1,.deck h2{font-weight:745;line-height:1.02;letter-spacing:-.057em}
.deck h1 em,.deck h2 em{font-style:normal;color:var(--accent)}
.deck p{font-size:23px;line-height:1.52;color:var(--secondary);letter-spacing:-.015em;font-weight:480}
.deck.ja h1,.deck.ja h2{letter-spacing:-.065em;line-height:1.25;font-weight:760}
.deck.ja p{letter-spacing:.005em;font-size:21px;line-height:1.68}
.deck-head,.edition-footer{position:absolute;left:66px;right:66px;display:flex;justify-content:space-between;align-items:center}
.deck-head{top:41px}.edition-footer{bottom:34px;color:var(--dim);font-size:11px;font-weight:710;letter-spacing:.155em}
.brand{display:flex;align-items:center;gap:7px;font-size:17px;font-weight:730;letter-spacing:-.03em}.brand>span:last-child{color:var(--dim);font-weight:500}
.mark{display:flex;gap:3px;transform:rotate(-12deg);margin-right:5px}.mark i{width:8px;height:15px;border-radius:3px 1px 1px 3px;background:var(--accent)}.mark i+i{border-radius:1px 3px 3px 1px;opacity:.48}
.edition{color:var(--dim);font-size:11px;letter-spacing:.13em;font-weight:700}
.cover-type,.hero-tally,.split-copy,.sample-inquiry,.copy-head,.storage-sample,.pair-head,.diagram,.browser-note,.integration-head,.integration-notes,.demo-note,.name-copy,.mascot-frame,.close-copy,.qr,.security-note{position:absolute}
.cover-type{left:66px;top:221px;width:640px;z-index:1}.cover-type h1{font-size:63px;line-height:1.1}.cover-type p{margin-top:24px}
.ja .cover-type{top:177px;width:620px}.ja .cover-type h1{font-size:53px}
.hero-tally{right:82px;top:199px;width:402px;display:grid;grid-template-columns:1fr 1fr;gap:12px;transform:rotate(-9deg)}
.wood{position:relative;border:1px solid #9e8261;border-radius:12px}
.wood.one{background:repeating-linear-gradient(167deg,#65807916 0,#65807916 1px,transparent 2px,transparent 9px),linear-gradient(135deg,#e6ece2,#c9caba)}
.wood.two{background:repeating-linear-gradient(167deg,#91552818 0,#91552818 1px,transparent 2px,transparent 9px),linear-gradient(135deg,#f5e1be,#ddbb88)}
.hero-tally .wood{height:264px;display:grid;place-items:center}
.hero-tally .wood::after{content:'';position:absolute;inset:20px 15px;border:1px solid #8b735046;border-radius:5px;pointer-events:none}
.hero-tally b{font-family:"Hiragino Mincho ProN","Yu Mincho",serif;color:#3e3326;font-size:72px;font-weight:600;transform:translateX(-22px)}
.hero-tally .two b{transform:translateX(22px)}
.seal{position:absolute;top:calc(50% - 42px);width:42px;height:84px;background:#ad3d27;pointer-events:none}
.seal.left{right:-1px;border-radius:84px 0 0 84px}.seal.right{left:-1px;border-radius:0 84px 84px 0}
.split-copy{left:66px;top:185px;width:510px}.split-copy h2{font-size:70px}.split-copy p{margin-top:24px}
.ja .split-copy h2{font-size:51px}
.sample-inquiry{top:112px;right:66px;width:477px;border:1px solid #cab89c;border-radius:15px;background:#fffbf4;overflow:hidden}
.sample-inquiry figcaption{padding:20px 23px 16px}.sample-inquiry small{display:block;font-size:11px;color:var(--dim);letter-spacing:.11em;font-weight:720}
.sample-inquiry figcaption>div{display:flex;justify-content:space-between;align-items:center;font-size:30px;letter-spacing:-.045em;font-weight:735;margin-top:3px}
.sample-inquiry figcaption span{font-size:15px;color:var(--dim);font-weight:620}
.field-set{padding:14px 23px;border-top:1px solid #e2d4bf}.field-set>strong{display:block;font-size:13px;color:var(--dim);margin-bottom:3px}
.field-set div{display:flex;justify-content:space-between;align-items:center;height:33px;font-size:18px}.field-set div span{color:var(--secondary)}
.confidential{background:#f6e5cf;border-top:1px solid #d7b791}.confidential>strong{color:#853420}.confidential b{color:#924b36;letter-spacing:.18em}
.passkey-chip{display:inline-block;padding:7px 13px;margin-top:7px;background:#9b3826;color:white;border-radius:5px;font-weight:720;font-size:14px}
.example-note{display:block;background:#fdf9ee;color:var(--dim);font-size:11px;padding:9px 23px 10px}
.copy-head{left:66px;right:66px;top:128px;text-align:center}
.copy-head h2{font-size:69px}.ja .copy-head h2{font-size:56px}
.copy-head p{margin:17px auto 0;max-width:825px}
.storage-sample{left:132px;right:132px;top:291px;border:1px solid #c7b291;border-radius:10px;background:#fff9ef;overflow:hidden}
.storage-title{padding:16px 23px;display:flex;align-items:center;gap:13px}.storage-title strong{font-size:24px;letter-spacing:-.035em;font-weight:750}
.storage-id{margin-left:auto;color:var(--dim);font-size:11px;letter-spacing:.095em;font-weight:660;white-space:nowrap}
.stamp{width:40px;height:40px;border:1px solid #a1432d;color:#963924;border-radius:6px;display:grid;place-items:center;font:700 14px/1 -apple-system,BlinkMacSystemFont,"Hiragino Sans",sans-serif;transform:rotate(-5deg);flex:0 0 auto}
.storage-columns{display:grid;grid-template-columns:1fr 2fr;border-top:1px solid #e2d4bf}
.storage-encrypted{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));background:#392b25;color:#fff4e4}
.storage-cell{padding:24px 25px 28px;display:grid;gap:8px}
.storage-cell span{font-size:16px;font-weight:680;color:var(--secondary)}
.storage-cell strong{font-size:50px;line-height:1.1;letter-spacing:-.055em}
.storage-cell small{font-size:13px;font-weight:650;color:var(--dim)}
.storage-encrypted .storage-cell + .storage-cell{border-left:1px solid #806556}
.storage-encrypted .storage-cell span{color:#fff4e4}
.storage-encrypted .storage-cell strong{color:#ffbf9c;font-family:ui-monospace,"SFMono-Regular",Menlo,monospace;font-size:48px;letter-spacing:-.05em}
.storage-encrypted .storage-cell small{color:#ead6c4}
.pair-head{left:66px;right:66px;text-align:center;top:107px}.pair-head h2{font-size:82px}.pair-head p{margin:21px auto 0}.ja .pair-head h2{font-size:58px}
.diagram{left:156px;right:156px;top:310px;display:grid;grid-template-columns:1fr 1fr;column-gap:20px;padding:20px 22px 0;border:1px solid #dbcaaf;border-radius:14px;background:#e8d9c267}
.diagram-token{height:181px;display:grid;grid-template-rows:17px 44px auto;align-content:start;row-gap:4px;padding:32px 43px 23px;font-size:18px;line-height:1.36;color:var(--secondary)}
.diagram-token.two{padding-left:56px}.diagram-token strong{font-size:36px;line-height:44px;color:var(--ink);letter-spacing:-.052em;display:block}
.diagram-token small{font-size:12px;letter-spacing:.11em;font-weight:750}
.ja .diagram-token strong{font-size:29px}.ja .diagram-token.two strong{font-size:32px}.ja .diagram-token{font-size:16px}
.diagram-token .seal{top:calc(50% - 29px);height:58px;width:29px}.diagram-token .seal.left{border-radius:58px 0 0 58px}.diagram-token .seal.right{border-radius:0 58px 58px 0}
.diagram .browser-note{position:static;grid-column:1 / -1;min-height:66px;display:grid;place-items:center;text-align:center;font-size:20px;line-height:1.4;color:var(--secondary);font-weight:630}
.integration-head{left:66px;top:200px;width:540px}.integration-head h2{font-size:67px;line-height:1.08}
.ja .integration-head{top:236px}.ja .integration-head h2{font-size:54px}
.integration-notes{left:635px;right:66px;top:162px;display:grid;gap:29px}
.integration-notes>div{border-top:1px solid var(--hair);padding-top:18px}
.integration-notes strong{display:block;font-size:29px;line-height:1.22;letter-spacing:-.032em;margin-bottom:12px}
.deck .integration-notes p{font-size:21px;line-height:1.52}
.ja .integration-notes{top:173px}.ja .integration-notes strong{font-size:27px}
.deck.ja .integration-notes p{font-size:19px;line-height:1.58}
.integration-support{display:block;color:var(--accent);font-size:15px;font-weight:680;margin-top:13px}
.demo .split-copy{top:161px}.demo .split-copy h2{font-size:68px}.ja.demo .split-copy h2{font-size:52px}
.inline-link,.github-url{display:inline-block;color:var(--accent);font-weight:720;text-decoration:none;border-bottom:2px solid #aa4c39;padding-bottom:3px;margin-top:24px;letter-spacing:-.022em}
.inline-link{font-size:23px}.inline-link span,.github-url span{margin-left:7px}
.sample-list{top:155px}.sample-list table{width:100%;border-collapse:collapse;text-align:left;font-size:15px}.sample-list thead{background:#f4e8d6;color:var(--dim);font-size:12px}.sample-list th,.sample-list td{padding:12px 12px;border-top:1px solid #eadfcb}.sample-list th:first-child{padding-left:23px}.sample-list tbody th{font-weight:700}
.list-bottom{border-top:1px solid #e4d4bb;background:#fff4e4;padding:14px 23px;color:var(--secondary);font-size:14px}
.deck p.demo-note{left:66px;right:66px;top:523px;padding-top:15px;border-top:1px solid var(--hair);font-size:15px;color:var(--dim);line-height:1.55}
.name-copy{left:82px;top:174px;width:488px}.name-glyph{font-size:105px;line-height:1.15;font-family:"Hiragino Mincho ProN","Yu Mincho",serif;color:var(--accent);margin-bottom:17px}
.name-copy h2{font-size:60px}.ja .name-copy h2{font-size:48px}.name-copy p{margin-top:18px;width:335px}
.mascot-frame{right:76px;top:110px;width:464px;height:464px;padding:15px;border:1px solid #d5c2a6;border-radius:8px;background:#f9f0e1;display:grid;place-items:center}
.mascot{display:block;width:100%;height:100%;object-fit:contain;object-position:center}
.close-copy{left:66px;top:153px;width:685px}.close-copy h2{font-size:87px}.ja .close-copy h2{font-size:68px}
.github-url{font-size:31px;margin-top:25px}.close-copy p{margin-top:17px}
.qr{right:122px;top:174px;display:grid;justify-items:center;gap:13px;padding:19px 19px 12px;border:1px solid #cbb492;background:#fffaf0;border-radius:11px;color:#514534;font-size:12px;letter-spacing:.18em;font-weight:780;text-decoration:none}
.qr img{width:171px;height:171px;display:block}
.deck p.security-note{left:66px;right:66px;top:523px;border-top:1px solid var(--hair);padding-top:15px;font-size:15px;color:var(--dim);line-height:1.55}
.ja p.demo-note,.ja p.security-note{font-size:16px}
</style>
