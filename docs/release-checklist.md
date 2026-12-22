# Checklist de distribuição — v0.0.1

**Status:** preparação privada; sem autorização para tornar o repositório público.

- [x] Tema único em `themes/tenet.yaml`.
- [x] Validação de integridade, YAML e execução no HA Core 2026.12.3.
- [x] Relatório de validação em desktop e navegador de iPhone.
- [x] Metadados HACS na raiz; versão mínima conservadora 2026.12.3.
- [x] Instruções de instalação manual, HACS (planejada) e desinstalação.
- [x] Licença MIT aprovada pelo responsável.
- [x] Revisar as três imagens demonstrativas: barras do navegador, endereço local e metadados retirados; pixels preservados no recorte.
- [ ] Revisar os demais arquivos e configurações do repositório antes de torná-lo público.
- [x] Adicionar capturas reais de desktop e iPhone ao README.
- [ ] Após autorização para publicação, configurar a validação oficial HACS em repositório público, confirmar execução sem custo e verificar o resultado. Enquanto privado, não executar ações externas que acessem o conteúdo.
- [ ] Testar instalação e desinstalação via HACS em ambiente limpo, sem cópias manuais duplicadas.
- [ ] Obter autorização explícita para repositório público e publicação da pré-release v0.0.1.
- [ ] Publicar release GitHub, após os checks requeridos.
- [ ] Avaliar submissão ao catálogo padrão HACS: repositório público, descrição, tópicos, issues habilitadas, imagens, validação oficial e release.

Documentação oficial:
- https://www.hacs.dev/docs/publish/theme/
- https://www.hacs.dev/docs/publish/start/
- https://www.hacs.dev/docs/publish/action/
- https://www.hacs.dev/docs/publish/include/

A pasta `lab/` não deve ser instalada no ambiente final: a distribuição HACS deve gerenciar exclusivamente o tema.
