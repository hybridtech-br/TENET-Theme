# Checklist de distribuição — v0.0.1 / v0.1.0

**Status:** repositório público desde 28/12/2026; pré-release v0.0.1 e versão estável v0.1.0 publicadas; instalação, atualização e remoção pelo Marketplace aprovadas no escopo do ambiente de testes; submissão ao catálogo realizada em 28/12/2026, aprovada em 29/12/2026 (horário de Brasília); disponibilidade confirmada em 30/12/2026.

## Empacotamento e documentação

- [x] Tema único em `themes/tenet.yaml`, modos claro e escuro nativos, com opção automática.
- [x] Validação de integridade, YAML e execução no HA Core 2026.12.3.
- [x] Relatório de validação em desktop e navegador de iPhone (ambos os modos); Auto confirmado no Windows.
- [x] Correção visual do contraste do sensor de janela aberta no modo claro (desktop).
- [x] Manifesto `hacs.json` na raiz, exigido também pelo Marketplace; nome TENET Theme e versão mínima conservadora 2026.12.3. Os campos legados são preservados para compatibilidade com HACS/validador. O Marketplace identifica o tema pelo conteúdo de `themes/`; o mínimo de versão é verificado para releases.
- [x] Documentação PT-BR e EN atualizada para o Marketplace nativo (desde HA 2026.11), instalação manual e remoção.
- [x] Link/badge oficial My Home Assistant; passos exclusivos do GitHub delimitados por marcadores de exclusão do README dentro do Marketplace (HA 2026.12+).
- [x] Licença MIT aprovada pelo responsável.
- [x] Capturas reais de desktop e iPhone no README, sem barras do navegador, endereço local ou metadados; modo escuro demonstrado.
- [x] Capturas reais do modo claro para o README: desktop e dois recortes do iPhone, sem endereço local, barras do navegador ou metadados pessoais; pixels dos recortes preservados.
- [x] Revisão inicial dos arquivos textuais atuais e históricos, inventário de imagens, configuração de visibilidade, licença e autoria. Consulte [revisão pré-publicação](validation/pre-publication.md).
- [x] Confirmar que o responsável aceita a exposição dos metadados de autoria corporativa no histórico público e aprovar a revisão final antes de mudar a visibilidade.
- [x] Obter autorização explícita para mudança de visibilidade e publicação de pré-release v0.0.1.

## Validação da distribuição

- [x] Após autorização e mudança para público, confirmar descrição, tópicos relevantes, Issues habilitadas e README correto (descrição corporativa, tópico `home-assistant`, Issues habilitadas e licença MIT).
- [x] Configurar o validador oficial `hacs/action` com categoria `theme`, sem ignorar verificações; confirmar execução gratuita e resultado aprovado. Não foram executadas ações externas no repositório privado. [Execução aprovada](https://github.com/hybridtech-br/TENET-Theme/actions/runs/52366718321), sem `ignore`, em executor padrão público.
- [x] Após os checks requeridos, publicar a [pré-release GitHub v0.0.1](https://github.com/hybridtech-br/TENET-Theme/releases/tag/v0.0.1). O Marketplace não acessa repositórios privados, mesmo com a conta GitHub conectada.
- [x] No HA-TENET, preservar backup da instalação manual fora do diretório de temas para evitar duplicidade. Não alterar a configuração do laboratório.
- [x] Testar o fluxo de Configurações → Marketplace → Adicionar a partir de link, com autenticação GitHub se solicitada; categoria Tema. A versão v0.0.1 apareceu em Instalar outra versão, sem precisar habilitar o seletor de pré-releases.
- [x] Verificar instalação do YAML em `/config/themes/tenet/`, recarga, seleção TENET Claro e Escuro, aparência e notificação de atualização. Auto confirmado na etapa manual anterior; não repetido após instalação (YAML idêntico).
- [x] Testar desinstalação pelo Marketplace, ausência de duplicidade de `tenet.yaml`, preservação do backup e arquivos do laboratório e `ha core check`. Não foi necessário restaurar o tema manual; não foi feito inventário de outros temas.
- [x] Validar atualização entre releases reais: v0.0.1 → v0.1.0, versão instalada igual à mais recente, SHA-256 idêntico e `ha core check` aprovado. [Relatório v0.1.0](validation/v0.1.0.md).

## Catálogo comunitário

- [x] Após validação de instalação/remoção e aprovação do responsável, publicar uma release estável completa: [v0.1.0](https://github.com/hybridtech-br/TENET-Theme/releases/tag/v0.1.0), após [validação oficial aprovada](https://github.com/hybridtech-br/TENET-Theme/actions/runs/52372944788).
- [x] Confirmar os requisitos oficiais: repositório público, descrição, tópicos, Issues, README, manifesto, imagens e validação `hacs/action` aprovada sem exclusões.
- [x] Preparar fork pessoal de `hacs/default`, branch baseada em `master`, adicionar `hybridtech-br/TENET-Theme` em ordem alfabética à lista JSON `theme` e abrir PR preenchendo o checklist oficial: [PR #17472](https://github.com/hacs/default/pull/17472). Alteração de uma linha, sem remoções, edição pelos mantenedores habilitada, sem solicitação manual de revisão.
- [x] Acompanhar a revisão dos mantenedores: PR #17472 incorporado em 30/12/2026 às 00:50 UTC (29/12/2026 às 21:50 em Brasília).
- [x] Confirmar presença efetiva no catálogo: entrada em [`hacs/default`, lista `theme`](https://github.com/hacs/default/blob/master/theme) e capturas do Marketplace fornecidas pelo responsável em 30/12/2026.

## Identidade visual no catálogo

- [x] Logo oficial TENET incluída no cabeçalho do README (imagem PNG original, 2172 × 724 pixels, sem alterações). Arquivo: `docs/images/tenet-logo.png`, SHA-256 `30b63958f9a564c12acf41775476d2d2ef687e82c12bdd9be10c7605f7b243e5`. A exibição no Marketplace ainda precisa ser confirmada.

- [ ] Ícone próprio do TENET na listagem e no cabeçalho do Marketplace: pendente de suporte da plataforma. No frontend 20261125.7 distribuído com Home Assistant Core 2026.12.3 e na branch padrão consultada em 30/12/2026, imagens de marca são carregadas somente para repositórios do tipo `integration` com domínio. Temas usam o ícone `mdiPalette` fixo. Referências: [renderização da listagem](https://github.com/home-assistant/frontend/blob/20261125.7/src/panels/marketplace/tools/repository-icon.ts), [cabeçalho](https://github.com/home-assistant/frontend/blob/20261125.7/src/panels/marketplace/dashboards/ha-marketplace-repository-dashboard.ts), [ícones por tipo](https://github.com/home-assistant/frontend/blob/20261125.7/src/panels/marketplace/tools/type-icon.ts). Não alterar o YAML homologado nem classificar o tema como integração para contornar essa limitação.

- [x] Solicitação de suporte a ícones personalizados para temas publicada na categoria Marketplace: [Discussion #6161](https://github.com/orgs/home-assistant/discussions/6161). A proposta prevê imagens PNG opcionais, validadas e fallback para o ícone padrão. A implementação depende dos mantenedores.
- [x] Atualização exclusivamente documental v0.1.1 autorizada em 30/12/2026. Comparação da v0.1.0 com a branch contendo a logo confirma o mesmo blob Git do YAML (`a2121e8646c20aa2d4ae2a585e76a53c7a088aea`), sem alterações em `hacs.json`, `themes/` ou `lab/`. Validação visual no Marketplace pendente.

## Referências oficiais

- [Marketplace — instalação e uso](https://www.home-assistant.io/integrations/marketplace/)
- [Publicar temas](https://contributors.home-assistant.io/marketplace/guides/themes/)
- [Manifesto hacs.json](https://contributors.home-assistant.io/marketplace/reference/hacs-json/)
- [Inclusão no catálogo](https://contributors.home-assistant.io/marketplace/guides/catalog/)
- [Home Assistant 2026.11 — transição HACS para Marketplace](https://www.home-assistant.io/blog/2026/11/04/release-202611/)

A pasta `lab/` é exclusiva do ambiente de desenvolvimento. A instalação via Marketplace deve gerenciar somente o tema. A meta de custo adicional permanece R$ 0,00.
