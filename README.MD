# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

## Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```

---

## Minha entrega

### Configure

![alt text](image.png)

### Estudar

**Prompt**

```
Me explica orquestração de múltiplos agentes de IA, usando como exemplo um pipeline que extrai e resume relatórios financeiros e tem um segundo agente validando o resumo.
Meu nível: programo em Python e uso agentes de código no dia a dia, sei o que é uma skill, mas nunca montei uma orquestração. Pode pular o básico, ir direto ao ponto e me dizer quando um segundo agente não vale a pena.
```

<details>
<summary>Resposta completa do DIO Agent</summary>

Boa! Já que você programa em Python e usa agentes no dia a dia, vamos direto à arquitetura e ao que muda na prática.

#### O que é orquestração de múltiplos agentes

Orquestrar múltiplos agentes é **dividir uma tarefa em papéis especializados com contextos isolados e passar um contrato estruturado entre eles**, usando código para controlar o fluxo.

A analogia mais fiel para o seu caso é a dupla **analista + auditor**: quem redige o resumo financeiro pode "alucinar" ou arredondar um número sem perceber; o auditor entra com a janela de contexto limpa, olhando apenas para o documento original e para o rascunho, com uma única missão: caçar inconsistências.

#### Exemplo prático: pipeline Extrator → Validador em Python

O padrão aqui é o **Generator–Evaluator** (gerador + avaliador) com loop limitado. Repare que **quem orquestra não precisa ser outro LLM**: na maioria das vezes, é código Python determinístico controlando estado e tentativas.

```python
from dataclasses import dataclass

@dataclass
class ResultadoValidacao:
    aprovado: bool
    correcoes: str  # vazio se aprovado

def rodar_pipeline(relatorio_bruto: str, max_tentativas: int = 3) -> str:
    feedback = ""

    for _ in range(max_tentativas):
        # Agente 1: focado em extrair e resumir (recebe feedback se for retry)
        resumo = agente_resumidor(
            relatorio=relatorio_bruto,
            feedback_anterior=feedback,
        )

        # Agente 2: contexto limpo, focado só em confrontar resumo x fonte
        validacao: ResultadoValidacao = agente_validador(
            relatorio=relatorio_bruto,
            resumo=resumo,
        )

        if validacao.aprovado:
            return resumo

        feedback = validacao.correcoes

    raise RuntimeError("Resumo não passou na validação após o limite de tentativas.")
```

Três pontos-chave desse desenho:

1. **Contexto isolado:** o `agente_validador` não herda o histórico de raciocínio do `agente_resumidor`, evitando viés de confirmação.
2. **Saída estruturada:** o validador devolve um objeto tipado (`aprovado` + `correcoes`), não texto solto.
3. **Trava de segurança (`max_tentativas`):** sem isso, dois agentes discordando viram um loop infinito queimando tokens.

#### Engano comum e quando um segundo agente NÃO vale a pena

O erro mais comum é achar que "mais agentes = sistema melhor". Na prática, cada agente extra adiciona **latência, custo e um novo ponto de falha**.

Não coloque um segundo agente quando:

- **Python determinístico resolve:** se você quer validar formato JSON, tipos ou se um valor numérico existe no texto, use `pydantic`, regex ou código Python puro. É instantâneo e custo zero.
- **Um único prompt ou skill já resolve com folga:** se o relatório é curto e um único agente bem instruído já entrega alta precisão, o segundo agente só dobra a conta.
- **Não há critério objetivo de validação:** se o validador só julga "qualidade subjetiva" sem confrontar uma fonte ou regra clara, ele vira teatro: aprova erros ou entra em ping-pong à toa.
- **O fluxo exige resposta em tempo real:** em chats ou APIs síncronas sensíveis a milissegundos, encadear agentes + retries costuma estourar o tempo aceitável.

#### Onde praticar isso na DIO

Se quiser transformar esse padrão em portfólio, vale explorar as trilhas de **Python e IA Generativa** em [dio.me](https://dio.me), especialmente nos **Desafios de Projeto** (onde você sobe a arquitetura no GitHub) e nos **Desafios Criativos** (focados em engenharia de prompt).

</details>

### Praticar

**Prompt**

```
Estou travado em um desafio de código.
O desafio pede o tamanho da maior substring sem caracteres repetidos.
Para "abcabcbb" o esperado é 3, mas meu código retorna 8:

def maior_substring(s):
    start = 0
    maior = 0
    for i, char in enumerate(s):
        visto = {}
        if char in visto and visto[char] >= start:
            start = visto[char] + 1
        visto[char] = i
        maior = max(maior, i - start + 1)
    return maior

Me ajuda a destravar sem dar a resposta pronta. Quero entender o erro fazendo um teste de mesa.
```


<details>
<summary>Resposta completa do DIO Agent</summary>

Boa ideia ir pelo teste de mesa! A lógica da sua janela deslizante (`start` e `i - start + 1`) está no caminho certo. O problema está no estado de uma variável durante o loop.

Vamos rodar o seu código passo a passo na entrada `"abcabcbb"`, olhando as 4 primeiras voltas do `for`:

| `i` | `char` | `visto` (antes do `if`) | `char in visto`? | `start` | `visto` (depois da linha `visto[char] = i`) | `maior` |
|---:|:---:|---|---:|---:|---|---:|
| `0` | `'a'` | `{}` | `False` | `0` | `{'a': 0}` | `1` |
| `1` | `'b'` | `{}` | `False` | `0` | `{'b': 1}` | `2` |
| `2` | `'c'` | `{}` | `False` | `0` | `{'c': 2}` | `3` |
| `3` | `'a'` | `{}` | `False` | `0` | `{'a': 3}` | `4` |

Repare no que acontece em `i = 3`: esse `'a'` já tinha aparecido em `i = 0`, então `start` deveria ter avançado para `1`, mas não avançou, e `maior` continuou crescendo até `8`.

Olhando para a coluna **`visto` (antes do `if`)**, por que o seu código não lembrou que `'a'` já tinha aparecido em `i = 0`, e o que você mudaria para ele guardar esse histórico?

</details>

### Planejar

**Prompt**

```
Quero montar um plano de estudos.
Trilha: https://www.dio.me/bootcamp/ci-t-jornada-genai
Objetivo: concluir em 4 semanas e aplicar o conteúdo em um projeto meu em Python.
Meu nível: intermediário.
Tempo: 1h30 por dia, de segunda a sexta.
```


<details>
<summary>Resposta completa do DIO Agent</summary>

Aqui está o seu plano de estudos estruturado com base na ementa oficial do **Bootcamp CI&T - Jornada GenAI** ([dio.me/bootcamp/ci-t-jornada-genai](https://www.dio.me/bootcamp/ci-t-jornada-genai)).

#### Resumo do plano

- **Trilha:** Bootcamp CI&T - Jornada GenAI (**21 horas** certificadas, 5 módulos, 19 atividades e 2 projetos de portfólio).
- **Seu ritmo:** 1h30 por dia, de segunda a sexta = **7h30 por semana** (**22h30** em 3 semanas).
- **Encaixe:** a conta fecha com uma folga de ~1h30 para você aplicar o que aprendeu direto no seu projeto em Python.

#### Semana 1 (7h30): Fundamentos, Skills e Prompts Estruturados

- **Módulo 1: Potencializando Sua Jornada com Inteligência Artificial e Agentes** *(4 atividades)*
  - Como você já tem nível intermediário e conhece *skills*, passe rápido pelas boas-vindas e fundamentos de ML/LLMs e foque no projeto prático **DIO Agent na Prática: Skills para Estudar, Praticar e Planejar Sua Carreira**.
- **Módulo 2: Prompt e Contexto: Do Objetivo ao Plano com IA** *(4 atividades)*
  - Engenharia de Prompts, definição de objetivo claro, quebra em passos e encaixe na rotina.
- **Aplicação no seu projeto Python:** defina o objetivo técnico do seu projeto e estruture os prompts/skills iniciais que vão apoiar o desenvolvimento.

#### Semana 2 (7h30): Assistentes, Agentes Autônomos e Specs

- **Módulo 3: Do Plano à Ação com um Assistente de IA** *(4 atividades)*
  - Antecipação de falhas, ajuste de rota, assistente de planejamento e ensaio com entrevistador de IA.
- **Módulo 4: Desenvolvendo Software com Agentes de IA: Da Spec ao Code Review** *(3 primeiras atividades)*
  - *Fundamentos de Agentes Autônomos*, *Visão Geral do Ecossistema de Agentes* e *Spec-Driven Development: Pare de Escrever Prompts, Comece a Escrever Specs*.
- **Aplicação no seu projeto Python:** antes de gerar código, escreva a `spec` (especificação clara de entrada, saída, regras e critérios de aceite) de uma funcionalidade real do seu projeto.

#### Semana 3 (7h30): Projeto Prático, Code Review e Fechamento

- **Módulo 4 (conclusão):** entregue o projeto **Spec-Driven Development na Prática: Da Spec ao Code Review com Agentes de IA**.
- **Módulo 5: Preparando Sua Candidatura ao CI&T Next Gen AI** *(3 atividades)*
  - Conteúdos sobre o programa de estágio, vivência na CI&T e preparação para entrevista com IA e desafio em grupo.
- **Consolidação (~1h30 de folga):** pegue a `spec` que você escreveu na Semana 2 e rode o ciclo completo no seu projeto em Python (Spec → implementação com agente → Code Review assistido).

#### Marcos de progresso

- **Fim da Semana 1:** Módulos 1 e 2 concluídos + 1º projeto (*DIO Agent na Prática*) no portfólio + escopo do seu projeto Python definido.
- **Fim da Semana 2:** Módulo 3 concluído + base de agentes e Spec-Driven Development fechada + primeira `spec` do seu projeto Python escrita.
- **Fim da Semana 3:** 2º projeto (*Spec-Driven Development na Prática*) entregue + Módulo 5 concluído + ciclo completo aplicado no seu projeto Python.

> **Dica:** dentro da página do bootcamp na DIO, você pode cadastrar essa rotina (segunda a sexta, 1h30/dia) na ferramenta **Meta de Estudo** para acompanhar seu avanço e receber lembretes por e-mail.

</details>

### Bônus: próximo passo

**Prompt**

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: um agente validador para o meu pipeline que resume relatórios financeiros, com um critério mínimo de qualidade.
Programação: intermediário em Python, com projetos próprios, mas ainda não trabalho como desenvolvedor.
Objetivo: evoluir um projeto de portfólio para vagas de IA aplicada e backend.
```

<details>
<summary>Resposta completa do DIO Agent</summary>

Dentro da **Carreira AI Builder** na DIO ([dio.me/careers/ai-builder](https://www.dio.me/careers/ai-builder)), existem quatro formações principais:

1. Formação Inteligência Artificial na Prática
2. Formação Inteligência Artificial Aplicada a Negócios
3. Formação Avançada em Orquestração de Agentes de IA
4. Formação Desenvolvimento de SaaS com IA e Claude Code

Para o seu momento (**Python intermediário, foco em vagas de IA aplicada e backend, e objetivo de construir um agente validador**), o próximo passo mais certeiro é a **Formação Avançada em Orquestração de Agentes de IA** *(disponível nos planos DIO PRO e DIO Global em [dio.me/planos](https://www.dio.me/planos))*.

Como você já programa em Python e está vendo fundamentos de agentes e *Spec-Driven Development* no Bootcamp, pular direto para orquestração evita repetir o básico e vai direto ao que diferencia um projeto de portfólio para backend e IA aplicada.

#### Como tornar esse agente validador forte para vagas de backend + IA

1. **Camada determinística antes do agente:** valide o formato de saída (ex.: `pydantic`) e cheque em Python puro se campos obrigatórios e números-chave batem com o texto original antes de gastar tokens com o validador.
2. **Critério mínimo objetivo (rubrica):** em vez de perguntar *"o resumo está bom?"*, faça o agente validador pontuar ou checar regras explícitas (ex.: sem números inventados, métricas essenciais presentes, tom factual) e devolver um resultado estruturado (`aprovado`, `motivo`, `pendencias`), com limite de tentativas (`max_retries`).
3. **Testes e observabilidade no GitHub:** crie um conjunto pequeno de testes com casos aprovados e casos com erro proposital (como um número trocado no resumo) para provar que o validador barra alucinações, além de registrar latência e taxa de reprovação nos logs.

</details>

### Como foi para você

Foi meu primeiro contato com o DIO Agent e gostei das respostas. Como já uso agentes no dia a dia, pulei o básico e fui para orquestração de agentes, com um exemplo ligado a um projeto meu, e a explicação mostrou bem quando um segundo agente não vale a pena.

No desafio de código, usei um bug de janela deslizante em Python, e o agente me guiou com um teste de mesa, sem entregar a solução. O plano de estudos também ficou bom: organizou o bootcamp em 3 semanas, com marcos claros e aplicação prática.