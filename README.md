# GoGuia

> Plataforma web que conecta turistas a guias locais verificados, reunindo descoberta de roteiros, comunicação, agendamento e pagamento em um único ambiente.

---

## Sobre o Projeto

O **GoGuia** facilita a descoberta e a contratação de passeios turísticos. Para os turistas, centraliza a busca de roteiros, o contato direto com o guia, a reserva, o pagamento via PIX (com suporte a cupons e cashback) e o acompanhamento das experiências. Para os guias locais, oferece ferramentas para divulgar serviços, organizar a agenda de disponibilidade e acompanhar ganhos, taxas e saques.

**Deploy da aplicação:** [go-guia.vercel.app](https://go-guia.vercel.app)

---

## Funcionalidades Principais

### Visitantes e Turistas
- **Descoberta de roteiros:** Busca por localização geográfica, filtro por categoria (*Lazer*, *Cultural* ou *Rural*) e busca textual por título, descrição, local ou nome do guia.
- **Detalhes do passeio:** Consulta de informações, preço, duração, itens inclusos, política de cancelamento, mapa de paradas, perfil público do guia e avaliações.
- **Agendamento e pagamento:** Seleção de data/horário conforme disponibilidade, reserva e checkout via PIX (com QR Code e código "copia e cola" — *simulado pelo back-end na versão atual*), além de aplicação de cupons e cashback.
- **Chat da reserva:** Comunicação direta com o guia a partir de uma reserva.
- **Favoritos e carteira digital:** Salvamento de roteiros de interesse e acompanhamento de pagamentos realizados, créditos promocionais, cashback e vouchers.
- **Denúncias e notificações:** Envio de denúncias sobre roteiros e avisos periódicos sobre reservas, pagamentos e mensagens.

### Guias Locais
- **Gestão de perfil:** Edição de biografia, idiomas, cidade, estado e foto de perfil.
- **Publicação de roteiros:** Criação de passeios (sujeita à aprovação administrativa), atualização de preço e ativação/desativação de roteiros.
- **Agenda e disponibilidade:** Configuração de dias da semana, horários disponíveis e datas bloqueadas.
- **Gestão de reservas e chat:** Consulta, aceite ou recusa de reservas pendentes e troca de mensagens com turistas.
- **Carteira financeira:** Visualização de saldo disponível, saldo pendente, ganhos do mês, taxas da plataforma, valor líquido, solicitação de saques (PIX ou conta bancária) e histórico de saques.

### Administração
- **Moderação e aprovação:** Aprovação ou recusa de cadastros de guias.
- **Gestão de catálogo e denúncias:** Destaque ou desativação de roteiros e consulta de denúncias.
- **Operação financeira e promoções:** Acompanhamento e atualização de status de saques e cadastro de cupons de desconto.

---

## Arquitetura e Tecnologias

O projeto é um front-end web desenvolvido com as seguintes tecnologias:

- **Framework:** Next.js 15 (App Router)
- **Biblioteca UI:** React 18 com TypeScript
- **Estilização e Componentes:** Tailwind CSS, Radix UI (padrão shadcn/ui) e MUI (seletor de datas e parte das telas)
- **Mapas:** MapLibre GL
- **Autenticação:** JWT enviado no cabeçalho `Authorization` (armazenado no navegador; resposta `401` encerra a sessão)
- **Atualizações em quase tempo real (polling):**
  - Pagamento (PIX): a cada `3` segundos
  - Chat: a cada `5` segundos
  - Notificações: a cada `15` segundos
- **Hospedagem:** Vercel (front-end) e Railway (API REST em produção)

> **Nota sobre o back-end:** Na versão atual especificada na documentação, o pagamento via PIX é simulado pelo servidor, a opção de cartão responde como indisponível, a taxa de comissão da plataforma é de **10%** e o cashback é de **5%**.

---

## Regras de Negócio em Destaque

- **RN-001 (Isenção para o turista):** Não há cobrança de taxas extras ou de conveniência para o turista no checkout.
- **RN-002 (Comissão da plataforma):** A comissão do GoGuia é descontada do valor total aprovado, e o restante vai para a carteira digital do guia.
- **RN-003 (Verificação obrigatória):** Apenas guias aprovados ("Verificado") têm seus roteiros exibidos na busca pública.
- **RN-004 (Avaliações verificadas):** Apenas turistas com passeio concluído podem avaliar o guia/roteiro (1 a 5 estrelas).
- **RN-005 (Bloqueio de conflito):** A agenda impede reservas sobrepostas em um mesmo dia e horário já confirmado.
- **RN-006 e RN-007 (Acesso e autenticação):** Visitantes não autenticados visualizam apenas uma amostra em destaque; a listagem completa e ações que alteram dados exigem login.

---

## Como Executar Localmente

### Pré-requisitos
- Node.js instalado
- Uma instância da API REST do GoGuia em execução (ou a URL da API em produção)

### Passos

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/EduardaBernardino/GoGuia_V2.git](https://github.com/EduardaBernardino/GoGuia_V2.git)
   cd GoGuia_V2
