# Estudando Finanças Pessoais com o NotebookLM 🚀

Este repositório foi criado para o desafio de projeto da DIO. A ideia aqui foi parar de usar a Inteligência Artificial como um "Google gourmet" e passar a usá-la como uma ferramenta de estudo ativo. 

Para isso, montei um caderno temático focado em **Finanças Pessoais para Iniciantes** usando o NotebookLM do Google.

---

## 🎯 O que eu quis resolver com esse estudo?

Entrar no mundo das finanças e investimentos é confuso porque tem muita informação solta (e muita gente querendo vender curso). Meu objetivo com esse material foi usar fontes oficiais para entender três coisas básicas:
1. Como organizar um salário de forma realista (usando regras como a 50/30/20).
2. O que é e como calcular de verdade uma reserva de emergência.
3. Perder o medo dos conceitos iniciais de Renda Fixa e Renda Variável.

---

## 🔍 Fontes que usei para alimentar a IA

Em vez de deixar a IA buscar na internet aberta, fiz o upload de 4 materiais oficiais e gratuitos no NotebookLM para garantir que as respostas fossem seguras:

*   **Caderno de Educação Financeira do Banco Central do Brasil** (Ótimo para entender orçamento).
*   **Guias de Orientação ao Investidor da CVM (Comissão de Valores Mobiliários)** (Focado em Renda Fixa).
*   **Manual de Educação Financeira do Consumidor da SENACON** (Para entender sobre controle de dívidas).
*   **Artigos técnicos públicos sobre planejamento e Reserva de Emergência.**

---

## 🧠 Engenharia de Prompts e o que deu errado no caminho (Cicatrizes)

Trabalhar com IA é tentativa e erro. Aqui está o registro de como precisei refinar os comandos para obter respostas úteis:

### O primeiro erro (Prompt muito solto)
*   **O que perguntei:** `Me explica o método 50/30/20.`
*   **O que a IA fez:** Deu uma resposta genérica que eu acharia em qualquer blog da internet. Ela ignorou completamente os PDFs que eu tinha subido.

### O acerto (Prompt direcionado)
*   **Como mudei o comando:** `Com base exclusiva nos arquivos que te enviei sobre orçamento, monte um exemplo prático de um salário de R$ 3.000,00 aplicando a regra 50/30/20. Separe por tópicos, mostre os valores em Reais e me diga de qual página/documento você tirou essa lógica.`
*   **O resultado:** Excelente. A IA calculou os valores exatos (R$ 1.500 para necessidades, R$ 900 para lazer e R$ 600 para o futuro) e indicou exatamente as notas de rodapé dos manuais do Banco Central.

### Perrengue que encontrei (Troubleshooting)
Nas primeiras tentativas de falar sobre investimentos, a IA tentou "alucinar" recomendando a compra de ações específicas de empresas. Tive que domar o prompt adicionando a regra: *"Responda apenas com o que está nos textos. Se não estiver lá, diga explicitamente que o documento não aborda esse assunto"*. Isso resolveu o problema.

---

## 📖 Miniguia de Estudos (Resultado Final)

### 📌 Resumo Direto ao Ponto
*   **A Regra do Jogo:** Organizar o dinheiro não é sobre cortar o cafezinho, é sobre distribuição. Separar 50% para o que importa para sobreviver e engolir o orgulho nos outros 50% é o que faz a engrenagem girar.
*   **Reserva de Emergência primeiro:** Não existe investir em ações sem ter de 3 a 6 meses do seu custo de vida guardados em algo que você consiga sacar no mesmo dia (liquidez imediata). A reserva serve para você não ter que vender seus investimentos com prejuízo quando o carro quebrar.

### 📚 Dicionário de Bolso (Glossário)
*   **Liquidez:** É o quão rápido você transforma um investimento em dinheiro na sua mão sem perder dinheiro no processo.
*   **Renda Fixa:** É o investimento "combinado". Você já sabe como o rendimento vai funcionar desde o primeiro dia.
*   **Renda Variável:** É o investimento onde você assume o risco. Pode render muito ou cair tudo, depende do mercado e da economia.
*   **Inflação:** O monstro invisível que faz o seu dinheiro valer menos a cada ano. Se seu investimento rende menos que a inflação, você está perdendo dinheiro.

### 🛠️ Prompts prontos para eu revisar a matéria depois
Gravei esses comandos no bloco de notas para usar no NotebookLM quando precisar relembrar o conteúdo:

1.  `"Finja que você é um professor carrasco de finanças. Faça uma pergunta de múltipla escolha por vez sobre Renda Fixa com base nos textos. Corrija minha resposta antes de passar para a próxima."`
2.  `"Extraia dos documentos uma lista com os 5 erros mais comuns que as pessoas cometem ao tentar montar uma reserva de emergência."`
