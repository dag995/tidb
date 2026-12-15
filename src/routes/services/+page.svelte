<script>
  import { Services } from '$lib/components/templates'
  
  const services = [
    { title: 'Industry Intelligence', header: 'Industry<br />Intelligence', color: '#5f4b4c', url: '/services/industry-intelligence' },
    { title: 'Actionable Insights', header: 'Actionable<br />Insights', color: '#59856e', url: '/services/actionable-insights/' },
    { title: 'Digital Strategy', header: 'Digital<br />Strategy', color: '#d6b777', url: '/services/digital-strategy/' },
    { title: 'Digital Marketing', header: 'Digital<br />Marketing', color: '#416691', url: '/services/digital-marketing' }
  ]
</script>

<svelte:head>
	<title>Services • TIDB</title>
</svelte:head>

<div class="tidb-wrap">
  <div class="tidb-container">
    
    <div class="intro">
      <h1 >The UK Interior Design Bureau</h1>
    </div>

    <div class="blobs">
      {#each services as s}
        <div style={`background-color:${s.color}`}>
          <div>
            <a href={s.url} title={s.title}>{@html s.header}</a>
          </div>
        </div>
      {/each}
    </div>
    
    <div class="w-860" style="max-width:660px;padding:20px;margin-top:40px;">
      <h2>How we help - services offered</h2>
      <p>We offer services ranging from advisory and consultancy through to full digital media marketing provision.  During consultation with us on your in-house resources, budget and priorities you can select which services are going to be the best fit. </p>
      <p>Our core focus is the creative specifier audience comprising interior designers, architects and other professional specifiers.  We also encompass related market audiences that you may wish to target such as property developers and hoteliers. We do not work with the consumer/retail market but purely specification or related business to business audiences.</p>
      <p>The UK Interior Design Bureau's services fall into four core categories.</p>
    </div>

    <div style="max-width:660px;padding:20px;margin:0 auto;">
      <h2>Industry Intelligence</h2>
      <p>Insider knowledge of how architects and interior designers source, evaluate and select products.</p>
      <p>We provide detailed intelligence on:</p>
      <ul class="icons">
        <li>The product attributes that matter most to creative specifiers, so your communications focus on what drives specification decisions</li>
        <li>The services creative specifiers need from a manufacturer, so you can remove every barrier to being specified</li>
        <li>The specification lifecycle and its influencers, so you can protect your specification against value-engineering</li>
      </ul>
    </div>

    <blockquote>
      <img src="/images/seven_meadows_ltd_logo.jpg" alt="Seven Meadows Interior Brands" title="Seven Meadows Interior Brands" style="width:120px;" />
      <p>I've sought similar guidance in the past but often found the advice to be too vague or generic to be actionable. The insights provided by TIDB were detailed and specific, allowing us to make informed decisions about our strategy moving forward.</p>      
      <cite>Yara Gremoli, Founder<br /><em>Forma 54</em></cite>
    </blockquote>

    <div style="max-width:660px;padding:20px;margin:0 auto;">
      <h2>Actionable Insights</h2>
      <p>Practical guidance on how to reach and engage creative specifiers</p>
      <ul class="icons">
        <li>A roadmap built around your product, positioning and budget</li>
        <li>Clear direction on where to focus your resources for growth and return on investment</li>
        <li>A scalable alternative to costly sales activities that have limited reach</li>
      </ul>
    </div>

    <blockquote>
      <img src="/images/dssel_logo.svg" alt="Double Stone Steel Europe Ltd" title="Double Stone Steel Europe Ltd" style="width:200px;" />
      <p>Working with Carol and Dan at TIDB over five years, we've gone from a standing start - selling China-manufactured product with no UK presence - to a fast-growing business. Their advice and strategy have educated the architect, specifier and client base, raised global awareness of our product, and tripled sales year on year.</p>
      <cite>Ian Desmond, Managing Director<br /><em>Double Stone Steel Europe Ltd</em></cite>
    </blockquote>
    
    <div class="blobs">
      {#each services as s}
        <div style={`background-color:${s.color}`}>
          <div>
            <a href={s.url} title={s.title}>{@html s.header}</a>
          </div>
        </div>
      {/each}
    </div>

    <Services />

  </div>
</div>

<style>
  .intro {
    padding:80px 20px 40px;
    max-width:560px;
    margin:0 auto;
  }
  .intro h1 {
    margin-bottom:0;
    padding-bottom:10px;
    text-align: center;
  }
  .icons {
    list-style-type:none;
    position: relative;
  }
  .icons li {
    position: relative;
  }
  .icons li:before {
    content: ' ';
    display:block;
    width:12px;
    height:12px;
    background:#CCC;
    position: relative;
    position: absolute;
    top:6px;
    left:-20px;
    border-radius: 6px;
  }
  .icons li:nth-child(1):before { background-color:rgb(95, 75, 76); border-top-right-radius:0; }
  .icons li:nth-child(2):before { background-color: rgb(89, 133, 110); border-bottom-left-radius:0; }
  .icons li:nth-child(3):before { background-color: rgb(214, 183, 119); border-bottom-right-radius:0; }
  .icons li:nth-child(4):before { background-color: rgb(65, 102, 145); border-top-left-radius:0; }

  .blobs {
    display: grid;
    grid-template-columns: auto auto auto auto;
    padding: 0;
    max-width:860px;
    margin:30px auto 0;
    overflow:hidden;
    padding:0 20px;
    
  }
  .blobs div {
    color:#FFF;
    border-radius:50% 50% 50% 0;
    aspect-ratio: 1;
    position: relative;
    overflow: hidden;
    width:calc(100% + 10px);
    margin-left:-5px;
    margin-right:-5px;
  }
  .blobs div a {
    color:#FFF;
  }
  .blobs div + div + div {
    border-radius:50% 0 50% 50%;
  }
  .blobs div:first-child {
    border-radius:0 50% 50% 50%;
  }
  .blobs div:last-child {
    border-radius:50% 50% 0 50%;
  }
  .blobs div div {
    font-size:1.4em;
    display:flex;
    height:100%;
    align-items: center;
    justify-content: center;
    box-sizing: border-box;
  }
  blockquote {
    position: relative;
    padding:100px 60px;
    margin:20px auto;
    border:0;
    max-width:860px;
    width:100%;
    background:#FFF;
  }

  blockquote:before,
  blockquote:after {
    display:block;
    position: relative;
    position: absolute;
    width:46px;
    height:46px;
  }

  blockquote:before {
    content: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 290 290" fill="%23122E49"><path d="M22.12 145v97.65h97.65V145H70.95c0-26.92 21.9-48.82 48.82-48.82V47.35c-53.93 0-97.65 43.72-97.65 97.65zm245.76-48.82V47.35c-53.93 0-97.65 43.72-97.65 97.65v97.65h97.65V145h-48.82c-.01-26.92 21.89-48.82 48.82-48.82z"></path></svg>');
    top:40px;
    left:40px;
  }

  blockquote:after {	
    content:url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 290 290" fill="%23122E49"><path d="M267.88 145V47.35h-97.65V145h48.82c0 26.92-21.9 48.82-48.82 48.82v48.82c53.93.01 97.65-43.71 97.65-97.64zM22.12 193.82v48.82c53.93 0 97.65-43.72 97.65-97.65V47.35H22.12V145h48.82c.01 26.92-21.89 48.82-48.82 48.82z"></path></svg>');
    bottom:40px;
    right:40px;
  }

  blockquote cite {
    font-style: normal;
  }
  @media (max-width: 600px) {
    .blobs {
      display: grid;
      grid-template-columns: auto auto;
    }
    .blobs div div {
      font-size:1.2em;
    }
  }
</style>