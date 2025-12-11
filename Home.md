<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Curso de Design - [Seu Nome]</title>
  <meta name="description" content="Curso de Design: do básico ao profissional. Aprenda edição, CapCut, identidade visual e como vender seus serviços." />
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#ff6b6b;--muted:#98a0b3;--white:#f8fafc}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,Arial,sans-serif;background:linear-gradient(180deg,#071022 0%, #07142a 100%);color:var(--white);-webkit-font-smoothing:antialiased}
    .container{max-width:980px;margin:40px auto;padding:24px}
    header{display:flex;align-items:center;justify-content:space-between}
    .logo{display:flex;gap:12px;align-items:center}
    .logo .mark{width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,#ff9a9e,#ff6b6b);display:flex;align-items:center;justify-content:center;font-weight:700;color:#071022}
    nav a{color:var(--muted);text-decoration:none;margin-left:18px;font-size:14px}
    .hero{display:grid;grid-template-columns:1fr 360px;gap:30px;align-items:center;margin-top:28px}
    h1{font-size:34px;margin:0 0 12px}
    p.lead{color:var(--muted);margin:0 0 18px}
    .cta{display:flex;gap:12px}
    .btn{padding:12px 18px;border-radius:10px;border:0;cursor:pointer;font-weight:600}
    .btn-primary{background:var(--accent);color:#071022}
    .btn-ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--white)}
    .card{background:rgba(255,255,255,0.03);padding:18px;border-radius:12px}
    .price{font-size:28px;font-weight:700}
    .list{margin-top:14px}
    .modules{display:grid;grid-template-columns:repeat(2,1fr);gap:14px;margin-top:26px}
    .module{background:rgba(255,255,255,0.02);padding:14px;border-radius:10px}
    footer{margin-top:40px;color:var(--muted);font-size:13px;text-align:center}
    @media(max-width:880px){.hero{grid-template-columns:1fr} .modules{grid-template-columns:1fr}}
    .badge{display:inline-block;padding:6px 10px;border-radius:999px;background:rgba(255,255,255,0.05);color:var(--muted);font-size:13px}
    .contact{display:flex;gap:8px;align-items:center}
    .whatsapp{display:inline-flex;align-items:center;gap:8px;background:#25D366;padding:10px 14px;border-radius:10px;color:#052017;font-weight:700;text-decoration:none}
    .note{font-size:13px;color:var(--muted);margin-top:8px}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">
        <div class="mark">D</div>
        <div>
          <div style="font-weight:700">Curso de Design</div>
          <div style="font-size:12px;color:var(--muted)">Design e vendas - aprenda do zero ao profissional</div>
        </div>
      </div>
      <nav>
        <a href="#sobre">Sobre</a>
        <a href="#modulos">Módulos</a>
        <a href="#precos">Preços</a>
        <a href="#contato">Contato</a>
      </nav>
    </header>

    <main class="hero">
      <section>
        <span class="badge">Novo • Vagas limitadas</span>
        <h1>Curso de Design: do básico ao profissional</h1>
        <p class="lead">Aprenda a criar artes que vendem, editar vídeos no CapCut, montar identidade visual e monetizar seus serviços usando WhatsApp e Instagram.</p>
        <div class="cta">
          <button class="btn btn-primary" onclick="openWhatsApp()">Quero me inscrever</button>
          <a class="btn btn-ghost" href="#precos">Ver preços</a>
        </div>

        <div class="modules" id="modulos">
          <div class="module">
            <strong>Módulo 1 — Fundamentos</strong>
            <p class="note">O que é design, ferramentas e primeiros projetos.</p>
          </div>
          <div class="module">
            <strong>Módulo 2 — Redes Sociais</strong>
            <p class="note">Templates para Instagram, Reels e posts que convertem.</p>
          </div>
          <div class="module">
            <strong>Módulo 3 — CapCut</strong>
            <p class="note">Edição de vídeos, transições e efeitos para Reels.</p>
          </div>
          <div class="module">
            <strong>Módulo 4 — Identidade Visual</strong>
            <p class="note">Logo, paleta de cores e manual básico de marca.</p>
          </div>
        </div>

      </section>

      <aside>
        <div class="card">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <div>
              <div style="font-size:13px;color:var(--muted)">Plano inicial</div>
              <div class="price">R$ 10,00</div>
            </div>
            <div style="text-align:right">
              <div style="font-size:12px;color:var(--muted)">Pagamento único</div>
              <div style="font-size:12px;color:var(--muted)">Acesso imediato</div>
            </div>
          </div>

          <div class="list">
            <div>• Aulas gravadas</div>
            <div>• Templates editáveis</div>
            <div>• Grupo exclusivo no WhatsApp</div>
          </div>

          <div style="margin-top:14px">
            <a class="whatsapp" id="waLink" href="#" target="_blank">Inscrever pelo WhatsApp</a>
            <div class="note">Ou envie e-mail para: cursos@seudominio.com</div>
          </div>
        </div>

        <div style="margin-top:12px;text-align:center;color:var(--muted);font-size:13px">
          <div>Garantia de 7 dias</div>
          <div>Suporte via WhatsApp</div>
        </div>
      </aside>
    </main>

    <section style="margin-top:36px" id="sobre">
      <h2>Sobre o curso</h2>
      <p class="note">Esse curso foi pensado para quem quer aprender design do zero e começar a vender serviços digitais. São aulas práticas com exercícios e materiais prontos para usar. Você poderá editar, criar peças profissionais e montar um portfólio para atrair clientes.</p>
    </section>

    <section style="margin-top:26px" id="precos">
      <h2>Planos e Preços</h2>
      <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:12px">
        <div class="card">
          <strong>Simples</strong>
          <div class="price">R$ 49,90</div>
          <div class="note">Aulas gravadas + Templates</div>
        </div>
        <div class="card">
          <strong>Amador</strong>
          <div class="price">R$ 89,90</div>
          <div class="note">Inclui revisão de 1 projeto</div>
        </div>
        <div class="card">
          <strong>Profissional</strong>
          <div class="price">R$ 19,99,</div>
          <div class="note">Mentoria + Portfólio</div>
        </div>
      </div>
    </section>

    <section style="margin-top:26px" id="contato">
      <h2>Contato</h2>
      <p class="note">Se tiver dúvidas, me chama no WhatsApp. Eu respondo rápido.</p>
      <div style="display:flex;gap:12px;flex-wrap:wrap">
        <a class="whatsapp" id="waBottom" href="#" target="_blank">Enviar WhatsApp</a>
        <a class="btn btn-ghost" href="mailto:cursos@seudominio.com">Enviar e-mail</a>
      </div>
    </section>

    <footer>
      © <span id="year"></span> Curso de Design • Criado automaticamente
    </footer>
  </div>

  <script>
    // Substitua o número abaixo pelo seu número com DDI e DDD (ex: 5511999999999)
    const WHATSAPP_NUMBER = "5573981828634";
    const prefilled = encodeURIComponent('Olá! Quero me inscrever no Curso de Design.');
    function waUrl(){ return `https://wa.me/${WHATSAPP_NUMBER}?text=${prefilled}` }
    function openWhatsApp(){ window.open(waUrl(), '_blank') }
    document.getElementById('waLink').href = waUrl();
    document.getElementById('waBottom').href = waUrl();
    document.getElementById('year').innerText = new Date().getFullYear();
  </script>
</body>
</html>
