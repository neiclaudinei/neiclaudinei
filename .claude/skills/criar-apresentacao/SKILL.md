---
name: criar-apresentacao
description: Use quando a pessoa quiser criar uma apresentação do zero com o Claude (ordem dos slides, texto de cada slide, ganchos de abertura, versão visual e roteiro de fala) ou gerar o arquivo PowerPoint no final.
---

# Criar apresentação com o Claude

Fluxo em 5 prompts, feitos **na mesma conversa**, nesta ordem. A ordem importa:
cada etapa usa o que já foi definido antes.

Antes de começar, pergunte (uma vez só): tema, público, duração, quantos slides
e objetivo (vender, ensinar, convencer ou informar). Se a pessoa já deu isso, não pergunte de novo.

## 1. Montador de roteiro
Organizar as ideias em uma sequência que conta uma história.
- Entregue: lista de slides com título e uma frase de mensagem por slide.
- Regra: 1 ideia por slide, máximo de 3 a 5 tópicos. Sugira abrir com o problema ou com a história, não com "quem sou eu".

## 2. Redator de slides
Transformar cada slide em texto curto.
- Entregue: para cada slide, título + até 6 palavras por linha + uma anotação de fala (o que dizer em 1 frase).
- Não invente números, nomes ou fontes. Se faltar dado, marque `[DADO A CONFIRMAR]`.

## 3. Criador de ganchos
Os primeiros 30 segundos definem a atenção do público.
- Entregue: 3 opções de abertura (pergunta, dado surpreendente, história curta).
- Confira a fonte de qualquer número antes de usar.

## 4. Simplificador visual
Menos texto no slide, mais imagem.
- Para cada slide: o que aparece na tela (gráfico, ícone, diagrama, foto) e o que a pessoa fala.
- Regra: se a frase do slide for igual à frase falada, corte uma das duas.

## 5. Treinador de fala
Anotações de fala e perguntas difíceis do público.
- Entregue: texto de fala por slide e 5 perguntas difíceis com resposta curta.
- Se a pessoa pedir para treinar: faça uma pergunta por vez e espere a resposta antes da próxima.

## Entrega em PowerPoint (opcional)
- Se o ambiente permitir criação de arquivos, use a skill `anthropic-skills:pptx` para gerar o `.pptx`.
- Caso contrário, entregue o texto organizado por slide, pronto para colar.
- Se a pessoa usa o Claude for PowerPoint (plano pago), a ferramenta cria o slide direto no PowerPoint.

## Saída final
Uma lista numerada com: slide, título, texto na tela, anotação de fala, sugestão visual.
Termine com a pergunta: "Quer que eu gere o arquivo .pptx agora?"
