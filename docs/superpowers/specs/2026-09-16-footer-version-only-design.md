# Design: Rodapé somente com a versão

## Objetivo

Remover do rodapé o crédito clicável para o repositório antigo e manter apenas a
versão da build do TeaWeb.

## Escopo

- Alterar `shared/js/ui/frames/footer/Renderer.tsx`.
- Remover o bloco visual `Open source on ...` e seu link.
- Manter `Version: {__build.version}` sem alterar a origem da versão.
- Não alterar conexão, atualização, carregamento remoto, estilos restantes ou
  comportamento da versão web/desktop.

## Validação

- Revisar o diff para confirmar que somente o rodapé e esta especificação foram
  alterados.
- Executar a verificação TypeScript do TeaWeb.
