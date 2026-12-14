<script>
  import { HowWeHelp } from "$lib/components/templates"

  let tabSet = $state('ii')
  const tabs = [
    { id: 'ii', title: 'Industry Intelligence' },
    { id: 'ai', title: 'Actionable Insights' },
    { id: 'ds', title: 'Digital Strategy' },
    { id: 'dm', title: 'Digital Marketing' },
  ]
</script>

<svelte:head>
	<title>How We Help • TIDB</title>
</svelte:head>

<div class="tidb-wrap">
  <div class="tidb-container">

    <div class="img_wrap">
      <p class="img">
        <img src="/images/idshowcase_home_01.jpg"
          alt="The Lanesborough Club, Spa Hotel London by 1508 London. The design concept is based on the Hotel's principles of 'Bespoke, Intuitive, Discrete and Intimate'."
          title="The Lanesborough Club, Spa Hotel London by 1508 London. The design concept is based on the Hotel's principles of 'Bespoke, Intuitive, Discrete and Intimate'."
        />
      </p>
      <div class="caption">
        The Lanesborough Club, Spa Hotel London by 1508 London. The design concept is based on the Hotel's principles of 'Bespoke, Intuitive, Discrete and Intimate'.
      </div>
    </div>

    <div class="intro">
      <h1>The UK Interior Design Bureau</h1>
      <h2>How we help - services offered</h2>
      <p>We offer services ranging from advisory and consultancy through to full digital media marketing provision.  During consultation with us on your in-house resources, budget and priorities we will work out between us which services are the right fit for your business.</p>
      <p>Our core focus is the creative specifier audience comprising interior designers, architects and other professional specifiers.</p>
      <p>We also encompass related market audiences that you may wish to target such as property developers and hoteliers. We do not work with the consumer/retail market but purely specification or related business to business audiences.</p>
      <p>The UK Interior Design Bureau's services fall into four core categories.</p>
    </div>
    
    <div class="tabs">
      <ul class="nav">
        {#each tabs as tab}
          <li class={tab.id === tabSet ? 'active' : ''}>
            <a 
              href="/" 
              onclick={e => { 
                e.preventDefault()
                tabSet = tab.id
              }}>{tab.title}</a>
          </li>
        {/each}
      </ul>

      {#if tabSet === 'ii' }
        <div class="tab">

          <div>
            <h2>Industry Intelligence</h2>
            <p>Insider knowledge of how architects and interior designers source, evaluate and select products.</p>
            <p>We provide detailed intelligence on:</p>
            <ul class="icons">
              <li>The product attributes that matter most to creative specifiers, so your communications focus on what drives specification decisions</li>
              <li>The services creative specifiers need from a manufacturer, so you can remove every barrier to being specified</li>
              <li>The specification lifecycle and its influencers, so you can protect your specification against value-engineering</li>
            </ul>

            <h3>Especially useful if you are:</h3>
            <ul class="icons">
              <li>a large corporate or medium-sized business with an in-house marketing team but lacking specialist knowledge of the creative specifier market</li>
              <li>a business dependent on being specified by interior designers and architects but losing specification sales</li>
              <li>an embassy or trade body needing to help your members get specified by interior designers and architects</li>
            </ul>
            <p>To book a call, email Carol at <a href="mailto:carol@tidb.co.uk" title="carol@tidb.co.uk">carol@tidb.co.uk</a></p>
          </div>

          <div>
            <blockquote>
              <img src="/images/silentgliss-logo.svg" alt="Silent Gliss, UK & International" title="Silent Gliss, UK & International" style="width:120px;" />
              <p>Carol provided us with clear insights into the world of creative specifiers and their roles and responsibilities within a design project. We learnt ... how to protect our product specifications against other 'influencers' in the contract chain.</p>
              <cite>Jeff Alexander, Training and Technical Support Manager<br /><em>Silent Gliss, UK & International</em></cite>
            </blockquote>
          </div>

        </div>

      {:else if tabSet === 'ai'}

        <div class="tab">
          
          <div>
            <h2>Actionable Insights</h2>
            <p>Practical guidance on how to reach and engage creative specifiers</p>
            <ul class="icons">
              <li>A roadmap built around your product, positioning and budget</li>
              <li>Clear direction on where to focus your resources for growth and return on investment</li>
              <li>A scalable alternative to costly sales activities that have limited reach</li>
            </ul>

            <h3>Especially useful if you are:</h3>
            <ul class="icons">
              <li>a start-up just entering the creative specifier market </li>
              <li>a business with a retail background needing a stronger foothold in the creative specifier market</li>
              <li>an owner-managed business doing all of your own marketing</li>
            </ul>
            <p>To book a call, email Carol at <a href="mailto:carol@tidb.co.uk" title="carol@tidb.co.uk">carol@tidb.co.uk</a></p>

          </div>
          
          <div>
            <blockquote>
              <img src="/images/dulux.svg" alt="Dulux" title="Dulux" style="width:80px;" />
              <p>The actionable insights provided by TIDB illuminated to our marketing team all of the product USPs that are crucial to the creative specifier, not just the aesthetic. As a result we have been enabled in proving our worth to creative specifiers and demonstrate through our product presentation, language and service that we are serious about serving this customer genre.</p>
              <cite>Vicki Fleming, Global Marketing Manager<br /><em>Dulux, Akzo Nobel, Slough, UK</em></cite>
            </blockquote>
          </div>

        </div>

      {:else if tabSet === 'ds'}

        <div class="tab">
          
          <div>
            <h2>Digital Strategy</h2>
            <p>A clear plan for your channels, priorities and measures of success</p>
            <ul class="icons">
              <li>An assessment of your current digital position</li>
              <li>Direction on which channels deserve your effort, including the role of social media</li>
              <li>Measurable objectives, with a sequence for achieving them</li>
            </ul>

            <h3>Especially useful if you are:</h3>
            <ul class="icons">
              <li>a business with an established route to market through interior designers and architects, needing to scale it up</li>
              <li>a service provider selling direct, wanting a second route to your market through interior designers and architects</li>
              <li>a business with a retail or distributor model, needing to establish direct sales to the creative specifier marke</li>
            </ul>
            <p>To book a call, email Carol at <a href="mailto:carol@tidb.co.uk" title="carol@tidb.co.uk">carol@tidb.co.uk</a></p>

          </div>

          <div>
            <blockquote>
              <img src="/images/seven_meadows_ltd_logo.jpg" alt="Seven Meadows Interior Brands" title="Seven Meadows Interior Brands" style="width:80px;" />
              <p>I've sought similar guidance in the past but often found the advice to be too vague or generic to be actionable. The insights provided by TIDB were detailed and specific, allowing us to make informed decisions about our strategy moving forward.</p>      
              <cite>Yara Gremoli, Founder<br /><em>Forma 54</em></cite>
            </blockquote>
          </div>

        </div>

      {:else if tabSet === 'dm'}

        <div class="tab">
          
          <div>
            <h2>Digital Marketing</h2>
            <p>Building an online resource connecting creative specifiers with your products</p>
            <p>Creating for you:</p>
            <ul class="icons">
              <li>Product and service visibility to creative specifiers at the point of searching and specifying</li>
              <li>A scalable infrastructure generating high-intent leads</li>
              <li>A sustainable and cost-effective source of new business without reliance on paid advertising or outbound sales</li>
            </ul>
            <h3>Especially useful if you are:</h3>
            <ul class="icons">
              <li>a manufacturer or fabricator diversifying into your own product range</li>
              <li>a business relying on outbound sales for 80% or more of its revenue, needing to balance this with inbound enquiries</li>
            </ul>
            <p>To book a call, email Carol at <a href="mailto:carol@tidb.co.uk" title="carol@tidb.co.uk">carol@tidb.co.uk</a></p>

          </div>

          <div>
            <blockquote>
              <img src="/images/jdl_logo.png" alt="John Desmond Limited" title="John Desmond Limited" style="width:120px;" />
              <p>Working with Carol and Dan at TIDB over five years, we've gone from a standing start - selling China-manufactured product with no UK presence - to a fast-growing business. Their advice and strategy have educated the architect, specifier and client base, raised global awareness of our product, and tripled sales year on year.</p>
              <cite>Ian Desmond, Managing Director<br /><em>Double Stone Steel Europe Ltd</em></cite>
            </blockquote>
          </div>

        </div>

      {/if}

    </div>

  </div>
</div>

<style>
  .intro {
    padding:80px 20px 0;
    max-width:560px;
    margin:0 auto;
  }
  .intro h1 {
    margin-bottom:0;
    padding-bottom:10px;
    text-align: center;
  }
  .intro h2 {
    color:#575757;
    font-size:1.8em;
    margin:0;
    text-align: center;
  }
  h3 {
    font-size:1.4em;
  }
  blockquote {
    position: relative;
    padding:60px 40px;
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
    width:26px;
    height:26px;
  }

  blockquote:before {
    content: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 290 290" fill="%23122E49"><path d="M22.12 145v97.65h97.65V145H70.95c0-26.92 21.9-48.82 48.82-48.82V47.35c-53.93 0-97.65 43.72-97.65 97.65zm245.76-48.82V47.35c-53.93 0-97.65 43.72-97.65 97.65v97.65h97.65V145h-48.82c-.01-26.92 21.89-48.82 48.82-48.82z"></path></svg>');
    top:10px;
    left:10px;
  }

  blockquote:after {	
    content:url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 290 290" fill="%23122E49"><path d="M267.88 145V47.35h-97.65V145h48.82c0 26.92-21.9 48.82-48.82 48.82v48.82c53.93.01 97.65-43.71 97.65-97.64zM22.12 193.82v48.82c53.93 0 97.65-43.72 97.65-97.65V47.35H22.12V145h48.82c.01 26.92-21.89 48.82-48.82 48.82z"></path></svg>');
    bottom:10px;
    right:10px;
  }

  blockquote p {
    font-size:0.8em;
    color:#666;
  }
  blockquote cite {
    font-style: normal;
    font-size:0.8em;
    color:#666;
  }
  .tabs {
    width:100%;
    margin-top:40px;
  }
  .tabs ul.nav {
    list-style-type: none;
    margin:0 0 10px;
    padding:0;
    width:100%;
    align-items: center;
    justify-content: center;
    display:flex;
    gap:10px;
  }
  .tabs ul.nav li {
    border:solid 1px #133C63;
    margin-bottom:10px;
    border-radius:6px;
  }
  .tabs ul.nav li a {
    padding:10px 20px;
    display:block;
  }
  .tabs ul.nav li.active {
    background:#133C63;
  }
  .tabs ul.nav li.active,
  .tabs ul.nav li.active a {
    color:#FFF;
  }

  .tab {
    display:flex;
    flex-basis:100%;
    width:100%;
    background:#FFF;
    padding:0 40px;
    align-items: center;
  }
  .tab div {
    flex-basis:70%;
    width:70%;
    display:block;
  }
  .tab div + div {
    flex-basis:30%;
    width:30%;
    display:block;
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

  @media (max-width: 600px) {
    .tab { 
      flex-wrap: wrap;
    }
  }
</style>