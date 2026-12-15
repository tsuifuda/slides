<script setup>
import { computed } from 'vue'

const props = defineProps({
  variant: { type: String, required: true },
  page: { type: String, required: true },
})
const isCover = computed(() => props.page === 'cover')
const direction = computed(() => ({
  gallery: ['A', 'Quiet clarity'],
  night: ['B', 'Two parts, one unlock'],
  paper: ['C', 'The paired token'],
}[props.variant]))
const requests = [
  ['Delivery estimate', 'Dec 12', 'Open'],
  ['Gift wrapping', 'Dec 11', 'Pending'],
  ['Order change', 'Dec 11', 'Resolved'],
]
</script>

<template>
  <div class="concept" :class="[variant, page]">
    <header class="mast">
      <div class="brand"><span class="brand-mark" aria-hidden="true"><i></i><i></i></span> Tsuifuda <span class="brand-tail">Passkey Vault</span></div>
      <div class="sample"><b>{{ direction[0] }}</b> {{ direction[1] }}</div>
    </header>

    <template v-if="isCover">
      <div class="cover-copy">
        <h1>Protect what’s private.<br /><em>Work as usual.</em></h1>
        <p>Encrypt selected fields in your existing database.</p>
      </div>
      <div v-if="variant === 'gallery'" class="mock hero-mock">
        <div class="mock-header"><div class="mock-icon" aria-hidden="true">≡</div><div><small>SUPPORT DESK</small><h3>Inquiries</h3></div><span class="counter">3 requests</span></div>
        <div class="mock-head"><span>Request</span><span>Received</span><span>Status</span></div>
        <div v-for="[subject, date, state] in requests" :key="subject" class="mock-row"><strong>{{ subject }}</strong><span>{{ date }}</span><span class="state" :class="state.toLowerCase()">{{ state }}</span></div>
        <div class="mock-footer"><span class="sealed-mark" aria-hidden="true">◉</span><div><strong>Customer details protected</strong><small>Open with a passkey when needed</small></div></div>
      </div>

      <div v-else class="tokens" aria-hidden="true">
        <svg viewBox="0 0 620 330" fill="none">
          <defs>
            <linearGradient :id="variant + '-blue'" x1="90" y1="40" x2="310" y2="290" gradientUnits="userSpaceOnUse">
              <stop :stop-color="variant === 'night' ? '#283e69' : '#e3e0d3'" />
              <stop offset="1" :stop-color="variant === 'night' ? '#0d1425' : '#c4c7b6'" />
            </linearGradient>
            <linearGradient :id="variant + '-warm'" x1="330" y1="40" x2="550" y2="300" gradientUnits="userSpaceOnUse">
              <stop :stop-color="variant === 'night' ? '#533344' : '#f5e3c4'" />
              <stop offset="1" :stop-color="variant === 'night' ? '#20101c' : '#e0bd8e'" />
            </linearGradient>
            <filter :id="variant + '-shadow'" x="-30%" y="-35%" width="170%" height="190%">
              <feDropShadow dx="6" dy="22" stdDeviation="16" flood-color="#180e09" :flood-opacity="variant === 'night' ? '.70' : '.17'" />
            </filter>
          </defs>
          <g class="left-token" :filter="`url(#${variant}-shadow)`">
            <path d="M82 62 Q82 39 105 39 H298 V102 C250 102 250 172 298 172 V284 H105 Q82 284 82 261 Z" :fill="`url(#${variant}-blue)`" />
            <path d="M82 62 Q82 39 105 39 H298 V102 C250 102 250 172 298 172 V284 H105 Q82 284 82 261 Z" class="token-outline" />
            <path d="M106 70 H271 M106 252 H271 M106 84 V237" class="token-detail" />
            <path d="M297 107 C257 107 257 167 297 167" class="token-seal" />
            <text x="123" y="186" class="token-letter">{{ variant === 'night' ? '01' : '対' }}</text>
            <text x="124" y="223" class="token-caption">DEVICE</text>
          </g>
          <g class="right-token" :filter="`url(#${variant}-shadow)`">
            <path d="M322 39 H515 Q538 39 538 62 V261 Q538 284 515 284 H322 V172 C274 172 274 102 322 102 Z" :fill="`url(#${variant}-warm)`" />
            <path d="M322 39 H515 Q538 39 538 62 V261 Q538 284 515 284 H322 V172 C274 172 274 102 322 102 Z" class="token-outline" />
            <path d="M351 70 H514 M351 252 H514 M514 84 V237" class="token-detail" />
            <path d="M328 107 C366 107 366 167 328 167" class="token-seal" />
            <text x="465" y="186" class="token-letter" text-anchor="end">{{ variant === 'night' ? '02' : '札' }}</text>
            <text x="464" y="223" class="token-caption" text-anchor="end">RELAY</text>
          </g>
        </svg>
      </div>
    </template>

    <template v-else>
      <div class="proof-copy">
        <div class="eyebrow">SUPPORT INBOX EXAMPLE</div>
        <h2>Same inbox.<br /><em>Different access.</em></h2>
        <p>Keep the fields your team works with visible.<br />Protect the details only approved staff need.</p>
      </div>
      <div v-if="variant === 'gallery'" class="mock proof-mock">
        <div class="mock-header"><div class="mock-icon" aria-hidden="true">≡</div><div><small>SUPPORT DESK</small><h3>Order change</h3></div><span class="counter">#1042</span></div>
        <div class="field-group">
          <small>READABLE DURING DAILY WORK</small>
          <div class="field-line"><span>Received</span><strong>Dec 12</strong></div>
          <div class="field-line"><span>Status</span><strong>Open</strong></div>
        </div>
        <div class="field-group locked-group">
          <small>ENCRYPTED CUSTOMER DETAILS</small>
          <div class="field-line"><span>Name</span><strong>••••••</strong></div>
          <div class="field-line"><span>Reply email</span><strong>••••••</strong></div>
          <div class="unlock">Open with passkey</div>
        </div>
      </div>

      <div v-else class="data-pair" aria-label="Example of readable and protected inquiry fields">
        <section>
          <div class="layer-label"><span>01</span> Readable</div>
          <div class="layer-rows"><div><span>Received</span><b>Dec 12</b></div><div><span>Status</span><b>Open</b></div></div>
          <div class="layer-footer">Filter and track inquiries as usual</div>
        </section>
        <section class="private-layer">
          <div class="layer-label"><span>02</span> Encrypted</div>
          <div class="layer-rows"><div><span>Name</span><b>•••••</b></div><div><span>Reply email</span><b>•••••</b></div></div>
          <div class="layer-footer">Open with a passkey when needed</div>
        </section>
      </div>
    </template>

    <footer class="folio">
      <span>{{ isCover ? 'OPEN-SOURCE FIELD ENCRYPTION' : 'ILLUSTRATIVE SUPPORT INBOX' }}</span>
      <span>{{ direction[0] }} / {{ isCover ? '01' : '02' }}</span>
    </footer>
  </div>
</template>

<style scoped>
.concept {
  position:absolute; inset:0; overflow:hidden; isolation:isolate; box-sizing:border-box;
  font-family: -apple-system, BlinkMacSystemFont, 'Helvetica Neue', Arial, sans-serif;
  color:var(--fg); background:var(--surface); font-feature-settings:"ss01" 1;
}
.concept * {box-sizing:border-box;}
.mast,.folio{position:absolute;left:64px;right:64px;display:flex;align-items:center;justify-content:space-between;z-index:2}
.mast{top:44px}.folio{bottom:34px;font-size:11px;letter-spacing:.16em;font-weight:640;color:var(--meta)}
.brand{display:flex;align-items:center;gap:8px;font-size:17px;font-weight:720;letter-spacing:-.03em}
.brand-mark{display:flex;gap:3px;transform:rotate(-12deg);margin-right:5px}.brand-mark i{width:8px;height:15px;border-radius:3px 1px 1px 3px;background:var(--accent)}
.brand-mark i+ i{border-radius:1px 3px 3px 1px;opacity:.5}
.brand-tail{font-weight:480;color:var(--meta)}
.sample{display:flex;align-items:center;gap:10px;color:var(--meta);font-weight:620;font-size:13px}
.sample b{display:grid;place-items:center;width:26px;height:26px;border:1px solid var(--line);border-radius:50%;color:var(--fg);font-size:12px}
.cover-copy,.proof-copy,.mock,.data-pair,.tokens{position:absolute;z-index:1}
h1,h2,h3,p{margin:0}
h1,h2{font-weight:750;letter-spacing:-.049em;line-height:.99}
h1 em,h2 em{font-style:normal;color:var(--accent)}
p{color:var(--muted);font-size:21px;line-height:1.43;letter-spacing:-.021em;font-weight:490}
.eyebrow{font-size:12px;font-weight:750;letter-spacing:.15em;color:var(--meta);margin-bottom:20px}
.gallery{--surface:#f8fafd;--fg:#131b2c;--muted:#434e64;--meta:#4d5d75;--accent:#215de8;--line:#bdcee7;
background:radial-gradient(ellipse at 84% 65%,#d9e7ff 0%,#eef4ff 34%,transparent 61%),#f9fbff}
.gallery::before{content:'';position:absolute;width:520px;height:510px;right:90px;top:92px;background:radial-gradient(ellipse,#cbdcff88,transparent 69%);border-radius:48%}
.gallery .cover-copy{top:193px;left:64px;width:585px}.gallery h1{font-size:71px}.gallery .cover-copy p{margin-top:30px;max-width:360px}
.gallery .proof-copy{top:163px;left:64px}.gallery h2{font-size:75px}.gallery .proof-copy p{margin-top:28px}
.mock{background:#fff;border:1px solid #e6edf8;border-radius:25px;overflow:hidden;color:#141e30;box-shadow:0 22px 68px #1a3e7926,0 3px 10px #21478012}
.hero-mock{top:143px;right:64px;width:461px}.proof-mock{top:125px;right:64px;width:486px}
.mock-header{display:flex;align-items:center;gap:12px;padding:24px 25px;background:#fff}
.mock-icon{display:grid;place-items:center;background:#e9f0ff;color:#215de8;font-size:22px;border-radius:12px;width:42px;height:42px;font-weight:750}
.mock-header small,.mock-footer small,.field-group small{display:block;color:#525e73;font-weight:680;font-size:10px;letter-spacing:.10em}
.mock-header h3{font-size:29px;letter-spacing:-.048em;line-height:1.12;font-weight:730;color:#131b2c}
.counter{margin-left:auto;color:#4e5d75;font-weight:620;font-size:12px}
.mock-head,.mock-row{display:grid;grid-template-columns:1.65fr .80fr .75fr;align-items:center;padding:0 25px;gap:9px}
.mock-head{height:33px;background:#f3f6fc;color:#53617b;font-size:11px;font-weight:740}
.mock-row{height:49px;border-bottom:1px solid #edf1f8;font-size:13px;color:#47536a}
.mock-row strong{font-size:14px;color:#182538}.state{justify-self:start;padding:4px 9px;border-radius:999px;background:#e8f0ff;color:#204bbb;font-size:11px;font-weight:740}
.state.pending{background:#fff3e2;color:#814a08}.state.resolved{background:#e8f7f0;color:#1b7652}
.mock-footer{display:flex;align-items:center;gap:11px;padding:18px 25px;background:#f8faff;font-size:13px}
.mock-footer small{margin-top:3px;letter-spacing:0;font-weight:530;font-size:12px}
.sealed-mark{font-size:20px;color:#215de8}
.field-group{padding:17px 25px;border-top:1px solid #edf1f8}.field-group small{margin-bottom:9px}
.field-line{display:flex;justify-content:space-between;align-items:center;height:34px;font-size:15px;color:#47536a}
.field-line strong{color:#14213a}.locked-group{background:#f2f6ff}.locked-group strong{color:#536890;letter-spacing:.15em}
.unlock{display:inline-block;margin-top:7px;padding:9px 13px;background:#215de8;color:#fff;border-radius:8px;font-size:13px;font-weight:700}
.night{--fg:#f3f6ff;--muted:#b0bbd2;--meta:#a3b0cb;--accent:#a7bdfd;--line:#4b5a7a;
background:radial-gradient(ellipse at 39% 71%,#1b3355 0%,transparent 44%),radial-gradient(ellipse at 67% 78%,#352037 0%,transparent 38%),#080c14}
.night .cover-copy{top:121px;text-align:center;width:100%}.night h1{font-size:68px}.night .cover-copy p{margin-top:22px}
.night .tokens{width:560px;left:320px;top:321px}.night .tokens svg{width:100%;display:block}
.night .token-outline{stroke:#809ad28a;stroke-width:1.6}.night .right-token .token-outline{stroke:#d69cb281}
.night .token-detail{stroke:#b7c7ed55;stroke-width:1.15}.night .token-seal{stroke:#9ae2fc;stroke-width:2.5}.night .right-token .token-seal{stroke:#ffc1d5}
.night .token-letter{font-size:47px;fill:#dce7ff;font-weight:600;letter-spacing:-.08em}.night .token-caption{font-size:12px;fill:#a7b6d7;letter-spacing:.17em;font-weight:690}
.night .right-token .token-letter{fill:#ffe1eb}.night .right-token .token-caption{fill:#e6b6c8}
.night .proof-copy{top:156px;left:64px}.night h2{font-size:77px}.night .proof-copy p{margin-top:27px}
.data-pair{display:grid;grid-template-columns:1fr 1fr;gap:14px}.night .data-pair{right:64px;top:198px;width:500px}
.data-pair section{min-width:0;border:1px solid var(--line);border-radius:16px;overflow:hidden;padding:17px}
.layer-label{font-size:19px;font-weight:750;letter-spacing:-.035em;display:flex;gap:9px;align-items:center}
.layer-label span{font-size:10px;letter-spacing:.06em;font-weight:680;border:1px solid var(--line);border-radius:50%;width:23px;height:23px;display:grid;place-items:center}
.layer-rows{margin:21px 0 15px}.layer-rows div{padding:10px 0;border-top:1px solid var(--line);display:flex;justify-content:space-between;align-items:center;gap:5px;font-size:14px;color:var(--muted)}
.layer-rows b{color:var(--fg);font-weight:725;white-space:nowrap}.layer-footer{font-size:12px;line-height:1.35;color:var(--meta)}
.night .data-pair section{background:linear-gradient(157deg,#182641,#111b2b);box-shadow:0 23px 44px #02061089}
.night .data-pair .private-layer{background:linear-gradient(157deg,#352339,#1e1424);--line:#68475f;--muted:#dec1d0;--meta:#e0adca;--fg:#f9eff4}
.paper{--fg:#27231c;--muted:#55473a;--meta:#5a4c3f;--accent:#a03d27;--line:#c8b59a;
background:radial-gradient(ellipse at 77% 53%,#f4e1c3 0%,transparent 60%),#f9f2e5}
.paper::before{content:'';position:absolute;inset:0;background:repeating-linear-gradient(164deg,#6d442606 0,#6d442606 1px,transparent 1px,transparent 6px);pointer-events:none}
.paper .cover-copy{top:194px;left:64px;max-width:590px}.paper h1{font-size:70px}.paper .cover-copy p{margin-top:30px;max-width:360px}
.paper .tokens{width:590px;top:167px;right:13px;transform:rotate(-9deg)}.paper .tokens svg{display:block;width:100%}
.paper .token-detail{stroke:#6e594248;stroke-width:1.3}.paper .token-outline{stroke:#64482665;stroke-width:2}
.paper .token-seal{stroke:#ac422a;stroke-width:4.5}.paper .token-letter{fill:#3e3227;font-family:serif;font-size:57px;font-weight:600}.paper .token-caption{fill:#524338;font-size:13px;letter-spacing:.17em;font-weight:760}
.paper .proof-copy{top:153px;left:64px}.paper h2{font-size:74px}.paper .proof-copy p{margin-top:24px}
.paper .data-pair{right:66px;top:166px;width:457px;gap:15px;transform:rotate(-3deg)}
.paper .data-pair section{border:1px solid #cdbb9d;border-radius:7px;background:#fdf8ed;box-shadow:7px 16px 25px #6044281c}
.paper .data-pair .private-layer{background:#f1dfc1;border-top:4px solid #aa4d34;transform:translateY(37px);--line:#c3a585}
</style>
