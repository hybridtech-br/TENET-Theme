# TENET Theme

![Logo oficial TENET / Official TENET logo](docs/images/tenet-logo.png)

Tema claro e escuro para Home Assistant desenvolvido pela **HYBRID Tecnologia Inteligente**.

**v0.1.1 — atualização documental: logo oficial e instruções do catálogo; YAML idêntico ao da v0.1.0 homologada.** [Versões no GitHub](https://github.com/hybridtech-br/TENET-Theme/releases). Instalação, atualização da v0.0.1 para v0.1.0 e desinstalação validadas no Marketplace (Core 2026.12.3). [Relatório da versão estável](docs/validation/v0.1.0.md).

**Disponível no catálogo comunitário do Marketplace / Available in the Marketplace community catalog.** [Inclusão aprovada / Catalog inclusion approved](https://github.com/hacs/default/pull/17472).

[Português](#português) · [English](#english)

## Prévia / Preview

### Escuro / Dark

![TENET Theme no dashboard de laboratório em desktop / TENET Theme on the desktop test dashboard](docs/images/tenet-desktop.webp)

**Mobile (iPhone):** [Visão geral / Overview](docs/images/tenet-mobile.webp) · [Controles / Controls](docs/images/tenet-mobile-controls.webp).

### Claro / Light

![TENET Theme claro no desktop / Light theme on desktop](docs/images/tenet-light-desktop.webp)

**Mobile (iPhone):** [Visão geral / Overview](docs/images/tenet-light-mobile.png) · [Controles / Controls](docs/images/tenet-light-mobile-controls.png).

Capturas reais da v0.0.1, com dados simulados; o dashboard demonstrativo não faz parte da instalação do tema. Recortes removem a interface do navegador. A captura escura de desktop antecede os refinamentos de layout móvel; as capturas claras de iPhone antecedem a correção específica do contraste da janela, que não aparece nesses recortes.

Actual v0.0.1 screenshots with simulated data; the sample dashboard is not installed with the theme. Browser chrome is cropped out. The dark desktop screenshot precedes the mobile layout refinements; the light iPhone screenshots precede the window contrast correction, which is not shown in these crops.

## Português

### Características
- Modo escuro azul-marinho e modo claro com fundo azul-claro suave, cartões brancos e destaques azuis.
- Modo automático acompanha a preferência de aparência do sistema.
- Estilo aplicado por variáveis nativas de tema do Home Assistant.
- Sem cartão personalizado, JavaScript, fonte externa ou dependência adicional.
- O tema modifica a aparência, não cria dashboards ou dispositivos.

### Compatibilidade
Validado no Home Assistant Core 2026.12.3 em navegador de desktop e de iPhone. Essa é a versão mínima conservadora declarada para distribuição inicial; versões anteriores, Android, aplicativo nativo e outros cenários ainda não foram validados. Modos Claro, Escuro e Auto; a alternância automática foi confirmada no Windows.

<!-- ha-marketplace:exclude-start -->
### Instalação pelo Marketplace

O Marketplace é nativo do Home Assistant desde 2026.11; não instale o HACS separadamente. O repositório é público e a [pré-release v0.0.1](https://github.com/hybridtech-br/TENET-Theme/releases/tag/v0.0.1) passou no [validador oficial](https://github.com/hybridtech-br/TENET-Theme/actions/runs/52366718321). A instalação e desinstalação da v0.0.1 e a atualização para a [v0.1.0 estável](https://github.com/hybridtech-br/TENET-Theme/releases/tag/v0.1.0) foram validadas no Home Assistant Core 2026.12.3.

Para instalar:

[![Abrir no Marketplace / Open in Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=hybridtech-br&repository=TENET-Theme&category=theme)

1. Como administrador, abra **Configurações → Marketplace → Explorar**.
2. Se solicitado, conecte sua conta GitHub pelo fluxo de autorização do dispositivo. Aceite o aviso do Marketplace após lê-lo.
3. Pesquise **TENET Theme**. Como alternativa, use **Adicionar a partir de link** com `https://github.com/hybridtech-br/TENET-Theme` e selecione **Tema (Theme)** se solicitado.
4. Antes de instalar, se houver uma instalação manual anterior, faça backup e mova sua cópia de `tenet.yaml` para fora de `themes/` para não duplicar o tema. Mantenha a configuração de temas habilitada conforme abaixo.
5. Abra o TENET Theme, confira a versão e selecione **Instalar**. Prefira a versão estável mais recente (v0.1.1). Se necessário, use o menu de três pontos → **Instalar outra versão**. Pré-releases podem ser habilitadas na integração Marketplace.
6. O Marketplace instala o tema em `/config/themes/tenet/` e recarrega os temas automaticamente. Abra seu perfil e selecione **TENET → Claro, Escuro ou Auto**.

A [inclusão no catálogo comunitário](https://github.com/hacs/default/pull/17472) foi aprovada. O ícone de paleta exibido na listagem e no cabeçalho é o padrão do Marketplace para temas no frontend distribuído com o Core 2026.12.3; ele não pode ser personalizado por um tema nessa versão. Veja a [documentação oficial](https://www.home-assistant.io/integrations/marketplace/).

### Instalação manual
1. Faça backup da configuração. Crie o diretório `themes` se necessário.
2. Certifique-se de que a configuração contém as linhas abaixo. Se já existir uma seção `frontend:`, incorpore a propriedade `themes` nela, sem duplicá-la.

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
3. Copie [tenet.yaml](themes/tenet.yaml) para `/config/themes/tenet.yaml` (ou para o diretório equivalente de configuração).
4. Valide a configuração. Se adicionou a seção `frontend` ou alterou a configuração principal, reinicie o Core quando for seguro.
5. Nas Ferramentas de desenvolvedor → Ações, execute `frontend.reload_themes`.
6. Abra o perfil de usuário e selecione **TENET → Claro, Escuro ou Auto**.

### Desinstalação

Selecione outro tema no perfil. Se instalado pelo Marketplace, abra a aba **Instalado**, encontre o TENET Theme e use a opção de desinstalação do repositório, confirmando a remoção. O Marketplace recarrega os temas. Se instalado manualmente, remova somente a cópia correspondente de `tenet.yaml` e execute `frontend.reload_themes`. Preserve os backups, os demais temas e a seção frontend.

<!-- ha-marketplace:exclude-end -->

## English

TENET is a native light and dark theme for Home Assistant, developed by **HYBRID Tecnologia Inteligente**. It changes the UI appearance without creating dashboards or entities and has no custom card, external font, or JavaScript dependency.

**v0.1.1** is a documentation-only update, preserving the exact YAML of v0.1.0 validated in v0.0.1 on Home Assistant Core 2026.12.3 in desktop and iPhone web browsers. Earlier releases, Android and native mobile apps have not been tested. Light and dark modes; automatic switching was confirmed on Windows.

<!-- ha-marketplace:exclude-start -->
### Marketplace install

Marketplace is built into Home Assistant since 2026.11; no separate HACS installation is required. This repository is public. The [v0.0.1 pre-release](https://github.com/hybridtech-br/TENET-Theme/releases/tag/v0.0.1) passed the [official validation action](https://github.com/hybridtech-br/TENET-Theme/actions/runs/52366718321). Marketplace installation and removal of v0.0.1, and the update to [stable v0.1.0](https://github.com/hybridtech-br/TENET-Theme/releases/tag/v0.1.0), were verified on Home Assistant Core 2026.12.3.

To install:

1. As an administrator, go to **Settings → Marketplace → Browse**.
2. Connect GitHub using device authorization if prompted, and review the Marketplace notice.
3. Search for **TENET Theme**. Alternatively, use **Add from link** with `https://github.com/hybridtech-br/TENET-Theme`; choose **Theme** if prompted.
4. Back up and move any previous manual TENET theme outside the `themes/` directory to avoid duplicate definitions. Keep theme support enabled as described below.
5. Open TENET Theme, review the version and select **Install**. Prefer the latest stable version (v0.1.1). If needed, use the three-dot menu → **Install another version**. Pre-releases can be enabled in Marketplace device settings.
6. Marketplace installs to `/config/themes/tenet/` and reloads themes automatically. Select **TENET → Light, Dark or Auto** in your profile.

The [community catalog submission](https://github.com/hacs/default/pull/17472) was approved. The palette icon in the listing and header is the Marketplace default for themes in the frontend shipped with Core 2026.12.3; themes cannot customize it in that version. See the [official documentation](https://www.home-assistant.io/integrations/marketplace/).

### Manual install
1. Back up your configuration and enable themes by merging `themes: !include_dir_merge_named themes` into the `frontend:` section of `configuration.yaml`. Do not duplicate the section.
2. Copy [tenet.yaml](themes/tenet.yaml) into your configuration's `themes/` directory.
3. Check the configuration; restart Core if the frontend configuration was changed.
4. Run `frontend.reload_themes` in Developer Tools → Actions and select **TENET** in your profile.

### Uninstall
Select another theme first. For a Marketplace installation, open **Installed**, select TENET Theme and uninstall the repository using its menu; themes reload automatically. For a manual installation, remove only its `tenet.yaml` file and run `frontend.reload_themes`. Preserve backups and other themes.

<!-- ha-marketplace:exclude-end -->

## Development / desenvolvimento

`lab/` contém somente o laboratório opt-in de desenvolvimento, com entidades simuladas e um dashboard de validação. **Não instale esses arquivos para utilizar o tema.** Consulte os relatórios de validação [v0.0.1](docs/validation/v0.0.1.md) e [v0.1.0](docs/validation/v0.1.0.md) e [o changelog](CHANGELOG.md).

## License / licença

[MIT](LICENSE) — © 2026 HYBRID Tecnologia Inteligente.

Projeto independente, sem afiliação oficial ao Home Assistant, ao Marketplace ou ao HACS.
