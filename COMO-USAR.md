# Como personalizar e publicar

## 1. Edite o arquivo `index.html`

Procure (Ctrl+F) por estes marcadores e troque pelos dados reais. Eles aparecem em vários pontos do arquivo:

- `[NOME DA CORRETORA]` → nome da sua mãe
- `[SEU NÚMERO]` / `55SEUNUMEROAQUI` → número de WhatsApp com DDI e DDD, só números (ex: `5511987654321`). Aparece em **3 lugares**: link do botão WhatsApp, link "Ligar agora" (`tel:`) e a constante `WHATSAPP_NUMBER` no `<script>` final.
- `[SEU NÚMERO]` no `tel:+55...` → mesmo número, formato de telefone
- `[NÚMERO]` / `[SEU NÚMERO]` do CRECI → número do CRECI dela
- `[BAIRROS / REGIÕES]` → bairros/regiões reais que ela atende
- `GTM-XXXXXXX` (aparece 2x) → o ID real do seu Google Tag Manager

## 2. Conectar o GTM e Analytics

1. Crie uma conta em [tagmanager.google.com](https://tagmanager.google.com) e pegue o ID (formato `GTM-XXXXXXX`).
2. Substitua `GTM-XXXXXXX` nos dois lugares do arquivo.
3. Dentro do GTM, crie:
   - Uma tag do **GA4 Configuration** (com o ID de medição do Google Analytics 4).
   - Gatilhos de **evento personalizado** para: `click_whatsapp`, `click_telefone`, `form_submission`, `scroll_depth` — a página já envia esses eventos para o `dataLayer` automaticamente.
4. Se for rodar anúncios (Google Ads / Meta Ads), marque o evento `form_submission` como conversão principal — é o evento mais próximo de um lead real.
5. Para Meta Ads, adicione o Pixel do Facebook como uma tag customizada dentro do próprio GTM (não precisa mexer no HTML).

## 3. Sobre o formulário

O formulário **não precisa de backend**: ao enviar, ele já abre o WhatsApp com uma mensagem pronta contendo nome, telefone e região de interesse. Isso garante que o lead chegue direto pra ela, mesmo sem CRM.

Se no futuro vocês quiserem também salvar os leads numa planilha ou CRM, dá pra adicionar isso depois com um serviço como Formspree, Google Sheets API ou uma função serverless da própria Vercel — posso montar isso quando quiser.

## 4. Publicar na Vercel

Forma mais simples (sem linha de comando):

1. Crie uma conta em [vercel.com](https://vercel.com).
2. No painel, clique em **Add New → Project**.
3. Escolha **"Deploy without Git"** / arraste a pasta com o `index.html`, ou suba a pasta para um repositório no GitHub e importe o repositório.
4. A Vercel detecta o HTML estático automaticamente e gera uma URL tipo `plano-plano-landing.vercel.app`.
5. Depois dá pra configurar um domínio próprio (ex: `www.nomedacorretora.com.br`) nas configurações do projeto.

## 5. Antes de publicar, confira

- [ ] Todos os marcadores `[...]` foram substituídos
- [ ] Número de WhatsApp testado (clique no botão e veja se abre a conversa certa)
- [ ] GTM-ID real configurado e testado no modo "Preview" do próprio GTM
- [ ] Testado no celular (a maioria dos cliques de imóvel vem de mobile)
