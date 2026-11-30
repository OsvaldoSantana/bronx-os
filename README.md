# 🧾 Bronx OS — registro de produção

![HTML e JavaScript](https://img.shields.io/badge/linguagens-HTML_%2B_JavaScript-e34f26?labelColor=30363d)
![Google Apps Script](https://img.shields.io/badge/integra%C3%A7%C3%A3o-Apps_Script-4285f4?labelColor=30363d)
![Manutenção a definir](https://img.shields.io/badge/manuten%C3%A7%C3%A3o-a_definir-facc15?labelColor=30363d)

**Uma interface para registrar a execução de um serviço por obra, localização e equipe.** OS significa **Ordem de Serviço**. O formulário envia um lançamento por profissional e permite consultar o histórico retornado pela integração.

| Público | Finalidade | Estado |
|---|---|---|
| Responsáveis pelo registro da produção em obra | Organizar serviço, período, área, profissionais e valores de mão de obra | 🟢 Interface implementada; 🟡 manutenção e backend reproduzível a definir |

**Percurso:** [Começar](#-começar) · [Registrar produção](#-registrar-produção) · [Como funciona](#-como-funciona) · [Planejamento](#planejamento) · [Arquitetura](docs/ARQUITETURA.md)

> **Legenda:** 🟢 Implementado/evidenciado · 🔵 Em andamento documentado · 🟡 Pendente/a definir · 🟣 Experimental · 🔴 Bloqueio/cuidado concreto. Cor e símbolo sempre vêm acompanhados de texto; “implementado” não significa homologado.

## 🎯 Propósito e direção

O foco demonstrado no código é capturar a produção no formulário e consultar os registros da integração. Esta base contém a interface original; a existência de [bronx-os-v2](https://github.com/OsvaldoSantana/bronx-os-v2) não prova que ela foi substituída ou descontinuada.

A continuidade desta versão, a divisão de responsabilidades entre versões e os próximos marcos estão **a definir**.

## 🚀 Começar

Para operar, utilize o endereço autorizado pelo responsável pela obra. Para examinar o projeto, você precisa de Git, navegador moderno, internet para o Tailwind CDN e um servidor HTTP local.

```bash
git clone https://github.com/OsvaldoSantana/bronx-os.git
cd bronx-os
python -m http.server 8000 --bind 127.0.0.1
```

Com Python 3 instalado, acesse [localhost:8000](http://localhost:8000). Se seu sistema usa `python3`, troque o comando. Não há dependências npm nem etapa de build.

> [!IMPORTANT]
> O endpoint do Google Apps Script está embutido em `index.html`, nas funções de envio e consulta. O código desse backend e suas permissões não estão neste repositório. Para testar gravações, configure uma implantação de desenvolvimento autorizada nas duas funções.

| Conferência | Evidência esperada |
|---|---|
| Servir por HTTP | `index.html` aberto sem uso de `file://` |
| Carregar referências | Obras, locais, serviços e profissionais vindos de `dados_referencia.json` |
| Confirmar a integração | Endpoint e contrato de requisição/resposta verificados pelo responsável |
| Conferir gravação | Lançamento localizado no histórico, sem confiar apenas no aviso de envio |

## 🧭 Registrar produção

1. Informe o responsável, a obra e a localização do serviço.
2. Selecione o serviço, o período e a área executada.
3. Adicione os integrantes da equipe, suas funções, valores unitários e a indicação de titular.
4. Confira o resumo e envie o lançamento.
5. Consulte o histórico e confirme que os registros esperados apareceram.

| Conceito | Significado no formulário |
|---|---|
| Área | Quantidade executada informada em metros quadrados |
| Equipe | Profissionais vinculados ao mesmo serviço |
| Titular | Marcação atribuída a um integrante no lançamento |
| Preço unitário de mão de obra | Valor informado por integrante para o serviço |
| Histórico | Lista obtida do backend; não é armazenada como backup no navegador |

> [!WARNING]
> O envio usa `fetch` com `mode: "no-cors"`. O navegador não consegue ler a resposta do POST para confirmar a persistência. A mensagem de sucesso da interface deve ser conferida com a leitura do histórico antes de repetir ou considerar concluído um envio.

## 🧩 Como funciona

```mermaid
flowchart TD
  R["Referências JSON"] --> F["Formulário e validação"]
  F --> E["Um POST por profissional"]
  E --> A["Google Apps Script externo"]
  A --> H["GET do histórico"]
  H --> T["Lista e filtros na interface"]
  T --> C{"Registro encontrado?"}
  C -->|Não| V["Verificar integração antes de reenviar"]
  C -->|Sim| Q["Conferir serviço e equipe"]
```

| Arquivo | Responsabilidade |
|---|---|
| [index.html](index.html) | Formulário, validação, envio e histórico |
| [dados_referencia.json](dados_referencia.json) | Obras, pavimentos, ambientes, serviços e colaboradores |
| [docs/ARQUITETURA.md](docs/ARQUITETURA.md) | Contrato observado e limites da comunicação |

O nome do responsável é lembrado por `localStorage`. Isso facilita preenchimento, mas não autentica o usuário e não conserva cópia dos registros de produção.

<a id="planejamento"></a>

## 🗺️ Planejamento
| Estado | Capacidade ou decisão | Evidência / esclarecimento necessário |
|---|---|---|
| 🟢 Implementado | Formulário de serviço e equipe | `validar`, `getTeamData` e `enviarOS` |
| 🟢 Implementado | Consulta e filtros do histórico | `fetchHistorico` e `renderHistory` |
| 🔴 Cuidado concreto | Confirmação de persistência do POST | Resposta opaca em `no-cors`; conferir histórico |
| 🟡 A definir | Versionamento do backend e contrato de integração | Apps Script não incluído |
| 🟡 A definir | Continuidade desta versão e relação com v2 | Decisão do mantenedor |
| 🟡 A definir | Licença e próximos marcos | Sem decisão registrada |

## 🤝 Contribuição e licença

Leia [CONTRIBUTING.md](CONTRIBUTING.md). Ao relatar falha de envio, informe horário aproximado, quantidade de integrantes e resultado da consulta, usando dados fictícios.

**Licença a definir.** Não existe `LICENSE` versionado. A autorização para reutilizar código, cadastros e marca precisa ser esclarecida com o titular dos direitos.

