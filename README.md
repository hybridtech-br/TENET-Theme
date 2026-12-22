# TENET Theme

Tema escuro para Home Assistant desenvolvido pela **HYBRID Tecnologia Inteligente**.

**v0.0.1 — protótipo escuro validado no ambiente de testes; publicação em preparação.**

[Português](#português) · [English](#english)

## Prévia / Preview

![TENET Theme no dashboard de laboratório em desktop / TENET Theme on the desktop test dashboard](docs/images/tenet-desktop.webp)

**Mobile (iPhone):** [Visão geral / Overview](docs/images/tenet-mobile.webp) · [Controles / Controls](docs/images/tenet-mobile-controls.webp).

Capturas reais do protótipo escuro v0.0.1, com dados simulados; o dashboard demonstrativo não faz parte da instalação do tema. Apenas recortes para remover a interface do navegador. A captura de desktop antecede os refinamentos de layout móvel do laboratório.

Actual screenshots of the v0.0.1 dark prototype with simulated data; the sample dashboard is not installed with the theme. Cropped to omit browser chrome. The desktop screenshot precedes the laboratory's mobile layout refinements.

## Português

### Características
- Fundo azul-marinho escuro, cartões discretos e destaques azuis.
- Estilo aplicado por variáveis nativas de tema do Home Assistant.
- Sem cartão personalizado, JavaScript, fonte externa ou dependência adicional.
- O tema modifica a aparência, não cria dashboards ou dispositivos.

### Compatibilidade
Validado no Home Assistant Core 2026.12.3 em navegador de desktop e de iPhone. Essa é a versão mínima conservadora declarada para distribuição inicial; versões anteriores, Android, aplicativo nativo e outros cenários ainda não foram validados. Apenas modo escuro nesta versão.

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
6. Abra o perfil de usuário e selecione **TENET → Escuro**.

### Instalação por HACS (planejada)
Após autorização da publicação e validação oficial:
1. Instale o HACS seguindo sua [documentação](https://www.hacs.dev/docs/use/).
2. Remova ou mova para fora de `themes/` uma cópia manual anterior do mesmo tema, preservando o arquivo de backup. Evite duas definições com o mesmo nome.
3. No HACS, adicione `hybridtech-br/TENET-Theme` como repositório personalizado da categoria **Theme** e faça o download.
4. Execute `frontend.reload_themes` e selecione TENET no perfil.

A instalação pelo HACS ainda não foi validada e o repositório não consta no catálogo padrão.

### Desinstalação
Selecione outro tema no perfil. Se instalado via HACS, remova-o pelo HACS; se instalado manualmente, remova exclusivamente o arquivo `tenet.yaml` correspondente. Execute `frontend.reload_themes`. Não apague outros temas, a seção frontend ou o diretório de configuração.

## English

TENET is a native dark theme for Home Assistant, developed by **HYBRID Tecnologia Inteligente**. It changes the UI appearance without creating dashboards or entities and has no custom card, external font, or JavaScript dependency.

**v0.0.1** was validated on Home Assistant Core 2026.12.3 in desktop and iPhone web browsers. Earlier releases, Android and native mobile apps have not been tested. Dark mode only.

### Manual install
1. Back up your configuration and enable themes by merging `themes: !include_dir_merge_named themes` into the `frontend:` section of `configuration.yaml`. Do not duplicate the section.
2. Copy [tenet.yaml](themes/tenet.yaml) into your configuration's `themes/` directory.
3. Check the configuration; restart Core if the frontend configuration was changed.
4. Run `frontend.reload_themes` in Developer Tools → Actions and select **TENET** in your profile.

### HACS (planned)
Once publication is authorized and validation passes, add `hybridtech-br/TENET-Theme` in HACS as a custom **Theme** repository. Remove any duplicate manual copy first, download the theme, reload themes and select TENET. HACS installation is not yet verified and this project is not in the default catalog.

### Uninstall
Select another theme, remove only the TENET file or uninstall it through HACS (according to the installation method), then reload themes.

## Development / desenvolvimento

`lab/` contém somente o laboratório opt-in de desenvolvimento, com entidades simuladas e um dashboard de validação. **Não instale esses arquivos para utilizar o tema.** Consulte [o relatório de validação](docs/validation/v0.0.1.md) e [o changelog](CHANGELOG.md).

## License / licença

[MIT](LICENSE) — © 2026 HYBRID Tecnologia Inteligente.

Projeto independente, sem afiliação oficial ao Home Assistant ou ao HACS.
