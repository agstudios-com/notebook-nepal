# Changes for your main index.html

Make these with Ctrl+F. Nothing else in your page needs to change. Steps 1 to 4 add post types, step 5 updates your Terms, and step 6 adds the wallet.

## 1. Post type on the upload form
Find `<label for="class-input">Class *</label>`. Paste this **above the `<div class="form-row">` that contains it**:

```html
<div class="form-row">
  <label for="type-input">Post type *</label>
  <select class="field" id="type-input">
    <option value="notes">Notes</option>
    <option value="question">Question paper</option>
    <option value="exercise">Exercise</option>
  </select>
</div>
```

## 2. Filter by type
Find `<label id="sort-wrap">` and paste this **above** it:

```html
<label>
  <span class="sr-only">Filter by type</span>
  <select class="field" id="type-filter">
    <option value="all">All types</option>
    <option value="notes">Notes</option>
    <option value="question">Question papers</option>
    <option value="exercise">Exercises</option>
  </select>
</label>
```

## 3. Script edits

**3a.** Find `(cl==='all'||n.className===cl)` and add right after it:
```js
&&($('type-filter').value==='all'||n.type===$('type-filter').value)
```

**3b.** Find `on('class-filter','change',render);` and add after it:
```js
on('type-filter','change',render);
```

**3c.** Find `fd.append('className',$('class-input').value);` and add after it:
```js
fd.append('type',$('type-input').value);
```

## 4. Show the type on cards and in the note window
There are two places containing `` `Class ${n.className} ``. In **both**, replace `` `Class ${n.className} `` with:
```js
`${({question:'Question paper',exercise:'Exercise'})[n.type]||'Notes'} · Class ${n.className} 
```

## 5. Terms (required, because points can now be cashed)

Replace `Points and codes have no cash value and cannot be sold, exchanged or transferred. Misused ones may be cancelled.` with:

> Points can be withdrawn as money at 100 points = NPR 10, with a minimum of NPR 50. Each request is reviewed and paid manually, and may be rejected with the points refunded. Points gained by fake accounts or other misuse may be cancelled. Points and codes cannot be sold or transferred.

Replace `अंक र कोडको नगद मूल्य हुँदैन; बेच्न, साट्न वा सार्न पाइँदैन। दुरुपयोग भए रद्द हुन सक्छ।` with:

> १०० अंक = रु. १० को दरले अंक रकममा झिक्न सकिन्छ; न्यूनतम रु. ५०। हरेक अनुरोध जाँचेर हातैले भुक्तानी गरिन्छ, र अस्वीकार भए अंक फिर्ता हुन्छ। नक्कली खाता वा दुरुपयोगबाट पाएका अंक रद्द हुन सक्छन्। अंक र कोड बेच्न वा सार्न पाइँदैन।

In the Privacy Policy, find `reports, points, used gift codes` and add after it: `, payout details (account name, wallet or bank number, QR image)`.

## 6. Wallet
Paste this whole block just **above `</body>`**:

```html
<!-- Notebook Nepal wallet -->
<style>
#nn-wallet-btn{font-weight:800;font-size:18px;min-width:40px}
#nn-wallet{width:min(440px,94vw);max-height:88vh;overflow:auto;border:1px solid var(--line);border-radius:16px;padding:20px;background:var(--white);color:var(--ink);box-shadow:var(--shadow)}
#nn-wallet::backdrop{background:rgba(0,0,0,.55)}
#nn-wallet h2,#nn-wallet h3{margin:0 0 8px}#nn-wallet h3{margin-top:18px;font-size:15px}
#nn-wallet form{display:grid;gap:9px}#nn-wallet label{display:grid;gap:4px;font-size:13px;font-weight:600}
#nn-wallet .field{width:100%}
.nn-sum{font-size:26px;font-weight:800;color:var(--accent)}
.nn-row{border-top:1px solid var(--line);padding:8px 0;font-size:13px;overflow-wrap:anywhere}
</style>
<dialog id="nn-wallet" aria-labelledby="nn-title">
  <h2 id="nn-title">Wallet</h2>
  <div class="nn-sum" id="nn-balance"></div>
  <div class="nn-row" id="nn-info"></div>
  <p id="nn-msg" role="status"></p>
  <h3>Request a payout</h3>
  <form id="nn-form">
    <label>Payment method
      <select class="field" name="method" id="nn-method">
        <option value="esewa">eSewa</option><option value="khalti">Khalti</option>
        <option value="fonepay">Fonepay</option><option value="bank">Bank transfer</option>
      </select></label>
    <label>Account holder name<input class="field" name="account_name" maxlength="80" required></label>
    <label id="nn-bank">Bank name<input class="field" name="bank_name" maxlength="80"></label>
    <label>Wallet ID, phone or account number<input class="field" name="account_id" maxlength="40"></label>
    <label>Payment QR image<input class="field" type="file" id="nn-qr" accept="image/png,image/jpeg,image/webp"></label>
    <label>Amount in NPR<input class="field" type="number" name="amount" id="nn-amount" step="1" required></label>
    <label id="nn-pass">Your password<input class="field" type="password" name="password" autocomplete="current-password"></label>
    <button class="btn btn-primary" type="submit" id="nn-send">Request payout</button>
  </form>
  <h3>Payout history</h3><div id="nn-payouts"></div>
  <h3>Recent points</h3><div id="nn-history"></div>
  <p><button class="btn btn-quiet" type="button" id="nn-close">Close</button></p>
</dialog>
<script>
(()=>{
  const $=id=>document.getElementById(id),dlg=$('nn-wallet'),form=$('nn-form');
  const btn=Object.assign(document.createElement('button'),{type:'button',id:'nn-wallet-btn',className:'btn btn-quiet',textContent:'$',title:'Wallet',hidden:true});
  btn.setAttribute('aria-label','Wallet');
  $('profile-btn').before(btn);
  const sync=()=>{btn.hidden=$('points-badge').hidden;if(btn.hidden&&dlg.open)dlg.close();};
  new MutationObserver(sync).observe($('points-badge'),{attributes:true});sync();
  const line=text=>Object.assign(document.createElement('div'),{className:'nn-row',textContent:text});
  const day=t=>new Date(t*1000).toLocaleDateString();
  const names={esewa:'eSewa',khalti:'Khalti',fonepay:'Fonepay',bank:'Bank transfer'};
  const states={pending:'Pending',approved:'Approved',completed:'Completed',rejected:'Rejected'};
  const reasons={opening:'Earlier balance',welcome:'Welcome bonus',publish:'Published a post',unlock:'Unlocked a post',appreciation:'Appreciations',referral:'Invite',gift_code:'Gift code',note_deleted:'Post deleted',admin:'Admin change',payout_request:'Payout request',payout_refund:'Payout refund'};
  async function api(action,body){
    const opt={credentials:'same-origin'};
    if(body)Object.assign(opt,{method:'POST',body,headers:{'X-NN':'1'}});
    let r,j;try{r=await fetch('/api/index.php?a='+action,opt);j=await r.json();}catch{throw new Error('Cannot reach the server. Please try again.');}
    if(!r.ok||j.error)throw new Error(j.error||'Server error. Please try again.');
    return j;
  }
  const fields=()=>{$('nn-bank').hidden=$('nn-method').value!=='bank';$('nn-bank').style.display=$('nn-bank').hidden?'none':'';};
  async function load(){
    const w=await api('wallet');
    $('user-points').textContent=w.points;
    $('nn-balance').textContent=`NPR ${w.availableNpr}`;
    $('nn-info').textContent=`${w.points} points. 100 points = NPR ${100/w.pointsPerNpr}. Minimum withdrawal NPR ${w.minNpr}. `+(w.uploadLimit===null?'Unlimited uploads.':`Uploads today: ${w.uploadsToday} of ${w.uploadLimit}.`);
    $('nn-amount').min=w.minNpr;
    $('nn-pass').hidden=!w.needsPassword;$('nn-pass').style.display=w.needsPassword?'':'none';
    const open=w.payouts.some(p=>p.status==='pending'||p.status==='approved');
    $('nn-send').disabled=open||w.availableNpr<w.minNpr;
    $('nn-send').textContent=open?'A request is being processed':w.availableNpr<w.minNpr?'Not enough points yet':'Request payout';
    $('nn-payouts').replaceChildren(...(w.payouts.length?w.payouts.map(p=>line(`#${p.id} · NPR ${p.npr} · ${names[p.method]} · ${states[p.status]} · ${day(p.updated)}`+(p.reference?` · Transaction ID: ${p.reference}`:'')+(p.status==='rejected'?` · Reason: ${p.note}. Points refunded.`:''))):[line('No payout requests yet.')]));
    $('nn-history').replaceChildren(...w.history.map(h=>line(`${day(h.created)} · ${reasons[h.reason]||h.reason} · ${h.delta>0?'+':''}${h.delta} · balance ${h.balance}`)));
  }
  // Keeps the QR readable while staying under the server's size limit.
  async function smallQr(file){
    const im=await createImageBitmap(file),c=document.createElement('canvas');let size=1000,blob;
    do{const s=Math.min(1,size/Math.max(im.width,im.height));c.width=Math.round(im.width*s);c.height=Math.round(im.height*s);
      const x=c.getContext('2d');x.fillStyle='#fff';x.fillRect(0,0,c.width,c.height);x.drawImage(im,0,0,c.width,c.height);
      blob=await new Promise(done=>c.toBlob(done,'image/jpeg',0.9));size-=150;}while(blob.size>290000&&size>=400);
    return blob;
  }
  btn.onclick=async()=>{$('nn-msg').textContent='';fields();dlg.showModal();try{await load();}catch(e){$('nn-msg').textContent=e.message;}};
  $('nn-close').onclick=()=>dlg.close();
  $('nn-method').onchange=fields;
  form.onsubmit=async e=>{
    e.preventDefault();$('nn-send').disabled=true;$('nn-msg').textContent='Sending…';
    try{
      const body=new FormData(form),file=$('nn-qr').files[0];
      if(file)body.append('qr',await smallQr(file),'qr.jpg');
      await api('withdraw',body);form.reset();fields();
      $('nn-msg').textContent='Request sent. You can follow its status below.';
    }catch(err){$('nn-msg').textContent=err.message;}
    try{await load();}catch{}
  };
  // Open a type directly with a link such as /?type=question
  const wanted=new URLSearchParams(location.search).get('type'),filter=$('type-filter');
  if(filter&&['notes','question','exercise'].includes(wanted)){filter.value=wanted;filter.dispatchEvent(new Event('change'));}
})();
</script>
```

## Using post types
- Students pick **Post type** when uploading and filter with **All types** next to the class filter.
- Direct links: `/?type=question`, `/?type=exercise`, `/?type=notes`.
- In code, every post from `a=state` has `n.type`: `notes`, `question` or `exercise`. Posts made earlier are `notes`.

## 7. Nepali labels
Find `const D={` near the bottom of your page and paste this right after the `{`:

```js
"Wallet":"वालेट","Request a payout":"भुक्तानी अनुरोध","Payment method":"भुक्तानी माध्यम","Bank transfer":"बैंक ट्रान्सफर","Account holder name":"खातावालाको नाम","Bank name":"बैंकको नाम","Wallet ID, phone or account number":"वालेट ID, फोन वा खाता नम्बर","Payment QR image":"भुक्तानी QR तस्बिर","Amount in NPR":"रकम (रु.)","Your password":"तपाईंको पासवर्ड","Request payout":"भुक्तानी माग्नुहोस्","Payout history":"भुक्तानी इतिहास","Recent points":"हालैका अंक","Close":"बन्द गर्नुहोस्","Post type *":"पोस्ट प्रकार *","All types":"सबै प्रकार","Notes":"नोट","Question paper":"प्रश्नपत्र","Question papers":"प्रश्नपत्रहरू","Exercise":"अभ्यास","Exercises":"अभ्यासहरू",
```
