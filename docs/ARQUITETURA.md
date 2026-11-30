# Arquitetura — Bronx OS

[← Voltar ao README](../README.md)

## 1. O que está dentro do repositório

[index.html](../index.html) concentra formulário, estilos e lógica JavaScript. [dados_referencia.json](../dados_referencia.json) oferece as opções de cadastro. Não há serviço backend versionado, manifesto de build ou configuração de hospedagem.

O Tailwind é carregado por CDN. Para o JSON ser lido por `fetch`, sirva a pasta por HTTP.

## 2. Contrato de envio observado

`enviarOS` monta uma base com responsável, obra, pavimento, ambiente, datas, área e observações. Em seguida gera um registro para cada integrante da equipe.

| Grupo | Campos principais |
|---|---|
| Contexto do serviço | `obra`, `pavimento`, `ambiente`, `servico` |
| Período e quantidade | `dataInicio`, `dataFim`, `areaM2` |
| Profissional | `colaborador`, `funcao`, `precoUnitMO`, `titular` |
| Registro | `responsavel`, `observacoes`, `timestamp` |

O cliente faz POST sequencial para cada registro. A representação JSON está no corpo. Formato aceito, persistência, deduplicação e autorização dependem da implantação Apps Script, que não está disponível no repositório.

## 3. Confirmação e falhas parciais

```mermaid
flowchart TD
  F["Formulário válido"] --> P["POST do integrante"]
  P --> M{"Há outro integrante?"}
  M -->|Sim| P
  M -->|Não| H["Atualizar histórico"]
  H --> C{"Todos os registros aparecem?"}
  C -->|Sim| OK["Conferência concluída"]
  C -->|Não| E["Investigar falha ou gravação parcial"]
```

O modo `no-cors` torna a resposta do POST opaca. Conseguir completar a chamada não prova que o backend aceitou o lançamento. Também não há uma transação única demonstrada para a equipe inteira.

`fetchHistorico` faz GET do mesmo endpoint e espera um array JSON. Em caso de erro, o código registra a falha no console e apresenta uma lista vazia. Portanto, lista vazia também pode representar falha de comunicação, e não ausência real de registros.

## 4. Separação entre dados

| Origem | Conteúdo | Limitação |
|---|---|---|
| JSON versionado | Opções de seleção | Não é histórico de produção |
| `localStorage` | Nome do responsável | Não autentica nem faz backup |
| Backend Apps Script | Lançamentos e histórico | Implementação e controles externos ao repositório |

## 5. Pontos de manutenção

- Cadastros: revisar a estrutura de `dados_referencia.json` antes de alterar opções.
- Validação e equipes: começar por `validar`, `getTeamData` e funções de titular.
- Comunicação: conferir as duas constantes de endpoint, em `enviarOS` e `fetchHistorico`.
- Confirmação: registrar o contrato do servidor antes de prometer sucesso persistido ou repetição segura.
- Evolução: definir o papel desta versão em relação ao [OS v2](https://github.com/OsvaldoSantana/bronx-os-v2).

Nenhum endpoint real precisa ser copiado para issues ou documentação de teste. Use um ambiente de desenvolvimento e dados fictícios para validar mudanças.

