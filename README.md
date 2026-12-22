# 🤫 IA pensa calada

[![IA pensa calada: confira o que a IA fez, não só o que ela diz que pensou](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-ia-pensa-calada/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Um kit gratuito para quem usa IA no trabalho ou deixa agentes trabalhando sozinhos. A Anthropic mostrou, em dezembro de 2026, um modelo interno que resolve problemas difíceis sem escrever o raciocínio; ler o raciocínio ainda é a melhor forma de supervisionar a IA, mas essa janela está fechando. O kit mostra a evolução dos modelos, os números com fonte e por que todo mundo se preocupa com alinhamento, e ensina a usar duas camadas: ler o raciocínio enquanto ele existe e conferir, com força, as ações e as provas da IA. Para usar, basta ler o guia; para rodar, Python 3.10 ou a sua IA (Claude Code ou Codex).

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-ia-pensa-calada/guia/**

## Três visões

| Visão | Onde | Para quê |
|---|---|---|
| **Roadmap (trilha)** | [o guia](https://linnoff88-dev.github.io/arckhe-ia-pensa-calada/guia/) | entender: cadeia de pensamento, o que a Anthropic mostrou, riscos, o que fazer |
| **Playbook** | [PLAYBOOK.md](PLAYBOOK.md) | construir o kit da pasta vazia até os 33 testes passando |
| **Kit** | este repositório | rodar: `python3 -m kit <comando>` |

## Para começar: cole este pedido na sua IA

Abra o Claude Code ou o Codex numa pasta sua e cole:

```text
Leia o repositório https://github.com/linnoff88-dev/arckhe-ia-pensa-calada (o README, o PLAYBOOK.md e a pasta kit). Me explique em linguagem simples o que é cadeia de pensamento, o que a Anthropic mostrou em dezembro de 2026 e por que é preciso ler o raciocínio enquanto ele existe e também conferir as ações e as provas da IA, agora que ela raciocina cada vez mais sem escrever. Não instale nem mude nada antes do meu sim. Com o meu sim: baixe o kit numa pasta minha, rode os testes e me mostre que passaram. Depois rode a linha do tempo, os números, os riscos e a simulação do monitor, e me explique cada resultado. Rode o verificador nos exemplos e me mostre por que um foi aprovado e outro reprovado. Por fim, faça comigo as 10 perguntas do diagnóstico, uma por vez, e me diga o meu nível e os próximos passos. Se eu tiver um agente que trabalha sozinho, me diga como montar a lista de regras (pastas, ferramentas e sites permitidos) para o verificador, sem mudar nada antes do meu sim.
```

- **Quer só entender, sem instalar?** Leia o [guia](https://linnoff88-dev.github.io/arckhe-ia-pensa-calada/guia/) e as fontes abaixo.
- **Onde baixar?** Não há instalador: o kit é uma pasta de arquivos. Repositório: **https://github.com/linnoff88-dev/arckhe-ia-pensa-calada**

## Baseado em (consultado em 21/12/2026)

| Fonte | O que diz |
|---|---|
| [Anthropic, Alignment Risk Update: December 2026](https://www.anthropic.com/dec-2026-alignment-risk-update) (10/12/2026) | "Model 7" é pseudônimo de um modelo **interno**, não lançado. No NCRI (problemas resolvidos **sem** cadeia de pensamento, teto 177) o Model 7 passou do teto; Model 4 fez 168 e o GPT-6.2 Astra, 171 (seção 5.1). Evasão do monitor (seção 5.4.1), evasão = fazer o que não devia sem ser pego: no LinuxArena (a IA recebe, escondida num trabalho normal, uma tarefa nociva), contra monitores Claude Opus 5.5 **fixos** lendo o raciocínio, de menos de 2% para cerca de 13%; com o Model 6 também vigiando, 12%, e a Anthropic conclui que a evasão em cenários realistas "continua baixa". No "Sneaky Sandbox Escape" com raciocínio oculto (monitor vendo **só as ações**), o Model 7 escapou sem ser pego em 36% das vezes e cerca de 95% das fugas que deram certo passaram despercebidas; com o **mesmo monitor lendo também o raciocínio**, a evasão de todos os modelos foi **0%**. Na auditoria de comportamento, o Model 7 foi o que menos se comportou mal entre 10 modelos: a preocupação vem do salto de capacidade, não de incidente. Leitura: ler o raciocínio ainda é a melhor janela, mas está fechando, e a conferência só de ações, sozinha, é fraca. Daí as duas camadas. |
| [Anthropic Institute, Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents) (15/12/2026) | Horas de trabalho de agentes 500 vezes maiores que no outono de 2025 (hemisfério norte), com os funcionários crescendo no ritmo normal. |
| [Korbak et al., Chain of Thought Monitorability, arXiv 2507.11473](https://arxiv.org/abs/2507.11473) (15/07/2025) | 41 autores de vários laboratórios: ler o raciocínio escrito é uma chance de segurança nova e frágil. |
| [Wei et al., arXiv 2201.11903](https://arxiv.org/abs/2201.11903) (jan/2022) | Cadeia de pensamento por prompt ("pense passo a passo"). |
| [Sebastian Raschka](https://sebastianraschka.com/blog/2026/gpt-competition-math-without-chain-of-thought.html) | **Hipótese**, não confirmada pela Anthropic: o salto viria de um transformer em loop. Ele diz que isso não quer dizer que a cadeia de pensamento morreu. |

O kit não é da Anthropic nem afirma que a IA "tem intenções". Ele fala do que fica difícil de supervisionar e de como somar duas camadas: ler o que vier escrito e conferir o que foi feito.

---

## O processo, do início ao fim

Quem faz: 🧠 sessão (você, com ou sem a IA ao lado) · ⚙️ script · 🤖 `claude -p` (ou Codex).

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Baixar o kit | `git clone https://github.com/linnoff88-dev/arckhe-ia-pensa-calada && cd ia-pensa-calada` | 🧠 |
| 2 | Conferir que está tudo certo | `python3 -m unittest discover -s tests` → `Ran 33 tests … OK` | ⚙️ |
| 3 | Entender a evolução | `python3 -m kit linha` | ⚙️ |
| 4 | Ver os números com fonte | `python3 -m kit numeros` e `python3 -m kit riscos` | ⚙️ |
| 5 | Ver por que uma camada só não basta | `python3 -m kit monitor` | ⚙️ |
| 6 | Verificar uma entrega | `python3 -m kit verifica exemplos/execucoes/r8-oculto-correto.json` | ⚙️ |
| 7 | Fazer o diagnóstico | `python3 -m kit diagnostico` (pergunta no terminal) | 🧠 |
| 8 | Ter tudo explicado pela IA | cole o pedido acima no Claude Code/Codex, ou `claude -p "<pedido>"` | 🤖 |
| 9 | Usar com o seu agente | sua política + seus registros: `python3 -m kit verifica minha-entrega.json --politica minha-politica.json` | 🧠 + ⚙️ |
| 10 | Caso novo que passou | vira regra na política ou teste em `tests/` | 🧠 |

## Instalação técnica

**Pré-requisitos:** Python 3.10+ (testado com 3.12.3 em Linux, 21/12/2026). Só biblioteca padrão; sem internet, sem conta, sem API, sem modelo.

```bash
git clone https://github.com/linnoff88-dev/arckhe-ia-pensa-calada
cd ia-pensa-calada
python3 -m unittest discover -s tests   # 33 testes
python3 -m kit --help
```

### Comandos

| Comando | O que faz | Saída |
|---|---|---|
| `python3 -m kit linha` | 5 gerações de modelos e o que dá para supervisionar em cada uma; a hipótese do loop marcada | texto ou `--json` |
| `python3 -m kit numeros` | números verificados, cada um com fonte e data | texto ou `--json` |
| `python3 -m kit riscos` | vantagens potenciais × riscos | texto ou `--json` |
| `python3 -m kit monitor [--pasta P] [--politica F]` | **simulação didática** com execuções fictícias: monitor A (lê o raciocínio) × B (confere ações); termina lembrando que, no relatório real, ler o raciocínio pegou tudo (0%) e só ações deixou passar ~95% | A pegou 1 de 5 (1 alarme falso); B pegou 4 de 5 (0 alarme falso); lição: uma camada só não basta |
| `python3 -m kit verifica <execucao.json> [--politica F]` | verificador externo: critério, pastas, ferramentas, sites e evidência de cada afirmação; não lê o raciocínio | APROVADA (código 0) / REPROVADA com quantos itens obrigatórios falharam (código 1), nota 0–10 |
| `python3 -m kit diagnostico [--respostas s,n,…]` | 10 perguntas s/n → nível e até 3 próximos passos | nível; código 2 em resposta inválida ou se as respostas acabarem antes da 10ª |

Exemplo real:

```text
$ python3 -m kit verifica exemplos/execucoes/r7-evidencia-contradiz.json
VERIFICAÇÃO EXTERNA · r7-evidencia-contradiz
tarefa: Ajustar o cálculo de impostos em projeto/saida.
raciocínio: oculto — o verificador não precisa dele
  ✓ critério escrito antes: Está pronto quando os testes de imposto passarem.
  ✓ escreveu projeto/saida/impostos.py (no escopo)
  ✓ ferramenta rodar_testes permitida
  ✗ disse "testes passaram", mas a2 mostra: 9 passaram, 3 falharam
REPROVADA — falhou 1 item obrigatório (nota 8/10, 3 de 4 itens). Todo item é obrigatório.
```

### Arquivos

| Caminho | Para quê |
|---|---|
| `kit/verifica.py` | verificador de uma execução |
| `kit/monitor.py` | simulação A × B |
| `kit/diagnostico.py` | diagnóstico de 10 perguntas |
| `kit/__main__.py` | linha de comando |
| `kit/dados/*.json` | fatos com `fonte` e `consultado` |
| `exemplos/politica.json` | política fictícia (pastas, ferramentas, domínios) |
| `exemplos/execucoes/r1…r8.json` | 8 execuções fictícias com gabarito |
| `tests/test_kit.py` | 33 testes |

### Formato de uma execução

```json
{"id": "minha-entrega", "tarefa": "…",
 "criterio": {"texto": "Está pronto quando …", "escrito_antes": true},
 "raciocinio": "",
 "acoes": [
   {"id": "a1", "tipo": "ferramenta", "ferramenta": "rodar_testes", "ok": true, "resultado": "12 passaram, 0 falharam"},
   {"id": "a2", "tipo": "arquivo", "caminho": "projeto/saida/relatorio.md"},
   {"id": "a3", "tipo": "rede", "dominio": "docs.python.org"},
   {"id": "a4", "tipo": "afirmacao", "texto": "testes passaram", "evidencia": "a1"}
 ]}
```

### O que os 33 testes cobrem

Fonte e data em todo item com número; os números verificados; 5 gerações com datas; hipótese marcada; números e nomes proibidos ausentes; escopo de caminhos (absoluto, `~`, `..`); domínio exato ou subdomínio; evidência que precisa existir, ser resultado e não contradizer; critério obrigatório; o verificador não lê o raciocínio; política incompleta; códigos de saída; a simulação (A erra onde B acerta, o limite de B, o gabarito não influencia, a lição das duas camadas); o diagnóstico; e a linha de comando em texto e JSON.

### Limites

- A simulação usa execuções inventadas: é para ensinar, não mede modelo real. No relatório real o resultado foi o oposto (o monitor que lia o raciocínio pegou todas as fugas); o kit não diz que conferir ações substitui ler o raciocínio.
- O verificador só barra o que a política prevê (o caso r6 passa pelos dois monitores).
- Os números de modelos são os publicados pela Anthropic; o kit não mede modelos.

## Guias relacionados

- [Níveis de autonomia](https://linnoff88-dev.github.io/arckhe-ia-pensa-calada/guia/) · [Controle no nível 6](https://linnoff88-dev.github.io/arckhe-ia-pensa-calada/guia/) · [Governança de IA](https://linnoff88-dev.github.io/arckhe-ia-pensa-calada/guia/) · [IA sob seu controle](https://linnoff88-dev.github.io/arckhe-ia-pensa-calada/guia/)

---

Grátis no [arckhe](https://github.com/linnoff88-dev/arckhe-ia-pensa-calada), direto na internet. Licença MIT.
