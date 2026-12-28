# Revisão pré-publicação — TENET Theme v0.0.1

**Data:** 28/12/2026  
**Responsável:** HYBRID Tecnologia Inteligente  
**Base revisada:** `dd411e18b53a81719cc32fad5ec417001f5f3679` (branch main); branch de desenvolvimento `dev/light-mode` incorporada.

## Procedimento e resultados

- Repositório privado, sem releases publicadas; Issues habilitadas, descrição corporativa correta e tópicos ainda não definidos.
- Inventário de arquivos e histórico: 17 commits alcançáveis, 24 versões distintas de arquivos textuais examinadas; três imagens previamente aprovadas no modo escuro.
- Busca textual por padrões de chaves privadas, tokens GitHub, atribuições de senha/token, endereço local de laboratório, IP da rede local, nome empresarial antigo e endereços de e-mail em arquivos: nenhuma ocorrência dos padrões pesquisados. Esta inspeção não substitui auditoria de segurança formal nem garante ausência absoluta de segredos.
- Metadados dos commits: autoria corporativa no domínio `hybridtech.com.br` e metadados GitHub. A publicação expõe também o histórico e seus metadados; confirmar aceite do responsável antes de mudar a visibilidade.
- Tema único `themes/tenet.yaml`, modos dark (155 variáveis) e light (156); modo dark original preservado. Sem JS, cartões personalizados ou dependências externas.
- Manifesto `hacs.json`, licença MIT, README bilíngue, changelog e relatório de validação presentes.
- Três novas imagens do modo claro: desktop após ajuste de contraste e dois recortes do iPhone anteriores a esse ajuste, sem mostrar a janela. Removidos navegador e endereço local; metadados pessoais removidos. Comparação de imagens decodificadas entre as regiões originais e os arquivos recortados indicou zero pixels diferentes, sem redimensionamento, edição de aparência ou imagens geradas.
- O laboratório contém dados simulados e não deve ser instalado com o tema.

## Pendências antes da distribuição

1. Confirmar aprovação do responsável para publicar o repositório e a pré-release, incluindo divulgação dos metadados corporativos do histórico.
2. Definir tópicos do repositório conforme os requisitos do catálogo.
3. Executar validação oficial do Marketplace após autorização e mudança de visibilidade, sem exclusão de verificações e sem custos adicionais.
4. Publicar pré-release e validar instalação/remoção pelo Marketplace nativo. A instalação manual já foi validada; a distribuição Marketplace ainda não.
5. Solicitar inclusão no catálogo somente após preencher os requisitos oficiais e obter autorização correspondente.

Não houve alteração de visibilidade, publicação de release ou execução de ações externas no repositório privado.

## Atualização de publicação — 28/12/2026

O responsável autorizou a exposição do histórico, a mudança de visibilidade e a publicação da pré-release v0.0.1. O repositório foi tornado público e o tópico `home-assistant` foi adicionado. A descrição, Issues e licença MIT foram reconfirmadas. A validação oficial e a pré-release permanecem pendentes; a inclusão no catálogo será uma etapa posterior.

## Resultado da distribuição inicial — 28/12/2026

A [validação oficial de tema](https://github.com/hybridtech-br/TENET-Theme/actions/runs/52366718321) terminou com sucesso, sem verificações ignoradas. A [pré-release v0.0.1](https://github.com/hybridtech-br/TENET-Theme/releases/tag/v0.0.1) foi publicada e a tag aponta para o commit validado `1d71a3fb9c99a43fdb76b90c61214b317f26dce2`. O YAML do tema é idêntico ao arquivo testado. A instalação e a remoção via Marketplace ainda precisam de validação no HA-TENET; não houve submissão ao catálogo.
