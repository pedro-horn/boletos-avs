# Boletos · AVS Veículos

Site para controlar os boletos do financeiro da AVS Veículos: alerta de vencidos e de quem vence hoje, calendário de vencimentos, boletos que se repetem todo mês e backup. Funciona no computador e no celular (dá para instalar como app).

## Contas usadas
- **GitHub:** conta do Pedro Horn (repositório `boletos-avs`), hospedado no GitHub Pages.
- **Firebase:** conta Google do Pedro (projeto "Boletos AVS"), plano gratuito Spark.
- Quem pode entrar: só os e-mails listados em `firestore.rules`.

## Como usar
1. Abra o site e toque em **Entrar com Google** com um e-mail autorizado.
2. **+ Novo boleto:** fornecedor, valor, vencimento e, se quiser, o código de barras (fica a um toque de copiar na hora de pagar).
3. Marque **Repete todo mês** em contas fixas (aluguel, energia, internet): ao marcar como pago, o do próximo mês é criado sozinho.
4. No celular: Safari → Compartilhar → **Adicionar à Tela de Início** (iPhone) ou menu ⋮ → **Instalar app** (Android).

## Adicionar ou tirar alguém da equipe
No Firebase: **Firestore Database → Regras**, edite a lista de e-mails em `equipe()` e clique em **Publicar**.

## Backup
No menu, **Baixar backup (.json)** salva todos os boletos. **Restaurar backup** junta o arquivo aos boletos atuais, sem duplicar. Faça um backup por mês e guarde fora do repositório (nunca envie backups para o GitHub).

## Arquivos
`index.html` (o site), `config.js` (configuração do Firebase — não é segredo, quem protege os dados são as regras), `firestore.rules`, `manifest.webmanifest`, `sw.js` e `icons/` (instalar como app e abrir offline).

Feito por Horn Films.
