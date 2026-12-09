# ⚽ Agente RAG: Explicador de Regras de Futebol

Agente conversacional que responde dúvidas sobre as **regras oficiais do futebol** usando **RAG (Retrieval-Augmented Generation)**. Cada resposta é gerada com base em trechos do documento oficial e mostra a página de onde a informação foi tirada.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabrielyudicosta-svg/agente-rag-regras-futebol/blob/main/agente_rag_regras_futebol.ipynb)

## 🎯 O problema

Modelos de linguagem podem responder com informações imprecisas ou inventadas quando não conhecem um assunto a fundo. Com RAG, o agente **consulta uma base de conhecimento externa antes de responder**, o que torna as respostas mais precisas e verificáveis.

Neste projeto, a base de conhecimento é o PDF oficial das regras do jogo da Federação Paulista de Futebol, com **232 páginas**.

## 🔄 Como funciona

```
PDF → Chunks → Embeddings → Vector Store → Retriever → LLM → Resposta
```

1. **Carregamento:** o PDF é lido com o `PyPDFLoader`.
2. **Chunks:** o texto é dividido em **654 pedaços** de até 500 caracteres, com sobreposição de 100.
3. **Embeddings:** cada chunk é transformado em um vetor numérico que representa seu significado, usando o modelo `gemini-embedding-001`.
4. **Vector Store:** os vetores são armazenados no **ChromaDB**.
5. **Retriever:** para cada pergunta, busca os **3 chunks mais parecidos** por similaridade.
6. **Resposta:** o **Gemini** gera a resposta com base nesses trechos e devolve as páginas de origem.

## 💬 Exemplo

**Pergunta:** O que caracteriza a posição de impedimento no futebol?

**Resposta do agente:** um jogador está em posição de impedimento se qualquer parte da cabeça, do corpo ou dos pés estiver no campo do adversário (excluindo a linha de meio de campo) e mais próxima da linha de fundo adversária do que a bola e o penúltimo adversário. Mãos e braços não são considerados.

**Fonte:** página 95 do documento oficial.

## 💡 Desafio resolvido

A camada gratuita da API do Gemini permite gerar embeddings de até **100 textos por minuto**. Para processar os 654 chunks sem ultrapassar esse limite, os embeddings são enviados **em lotes de 90, com pausas de 65 segundos** entre eles.

## 🛠️ Tecnologias

- Python
- Google Colab
- LangChain
- Google Gemini (LLM e embeddings)
- ChromaDB
- PyPDF

## ▶️ Como executar

1. Clique no botão **Open in Colab** acima.
2. Gere uma chave gratuita da API do Gemini no [Google AI Studio](https://aistudio.google.com).
3. No Colab, adicione a chave nos **Secrets** (ícone 🔑) com o nome `GOOGLE_API_KEY` e ative o acesso ao notebook.
4. Baixe o PDF de regras do jogo no site da Federação Paulista de Futebol.
5. Execute as células em ordem e envie o PDF quando solicitado.

## 👤 Autor

**Gabriel Yudi Costa**

[LinkedIn](https://www.linkedin.com/in/gabriel-costga) · [GitHub](https://github.com/gabrielyudicosta-svg)
