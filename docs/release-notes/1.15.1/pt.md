# Summer Browser 1.15.1

Publicado em 20 de julho de 2026

O Summer Browser 1.15.1 acrescenta configurações e widgets às aplicações Summer e inclui um sistema «Em reprodução» completo. O navegador passa a preencher automaticamente dados de pagamento e de perfis multilingues. O Summer foi preparado para distribuição na Mac App Store.

## Destaques

- Foi adicionado o widget «Em reprodução», que acompanha áudio e vídeo ativos entre separadores, mostra uma imagem ou uma pré-visualização de vídeo em direto e oferece comandos de reprodução, posição, volume, fonte e foco.
- Foram adicionados widgets fornecidos pelas aplicações com execução isolada, ações mediadas pelo anfitrião, tamanhos adaptáveis predefinidos, arrastamento, modo flutuante, ancoragem, desencaixe, persistência e controlo automático de visibilidade.
- Foram adicionadas definições declarativas para aplicações Summer, com secções, campos condicionais, validação, valores secretos, reposição e configuração integrada nas informações da aplicação.
- Foi adicionado o preenchimento automático de cartões de pagamento guardados, com armazenamento local seguro, gestão de cartões, deteção de campos e interface de definições.
- Foram adicionados pacotes para a Mac App Store, direitos de aplicação, suporte de execução em isolamento e ferramentas de publicação automática.

## Aplicações Summer e widgets

- As aplicações podem incluir um ou mais widgets e disponibilizá-los na área «Aplicativos e widgets» nas definições.
- Foi adicionado um SDK de widgets reutilizável para contexto da aplicação, ações do anfitrião, arrastamento, aspeto em repouso e transmissão de fotogramas da tela.
- Foram adicionados limites de permissões dos widgets e validação de HTML, scripts, estilos, recursos e comandos do anfitrião fornecidos pelas aplicações.
- Foram adicionados documentação de widgets, cobertura do esquema, exemplos e testes automáticos de ciclo de vida, ancoragem, isolamento e conteúdos multimédia.
- Foram adicionadas definições configuráveis do CaptainWord e as opções passaram para o contrato de definições das aplicações Summer.
- As informações da aplicação têm um separador «Configurações». Descrições, metadados, indicadores de estado, ações, pré-visualizações de imagens e definições integradas são plenamente legíveis em modo claro.

## Preenchimento automático e importação de navegadores

- Foram adicionados perfis de cartão, apresentação da marca do cartão, edição, eliminação e preenchimento automático de formulários de cartão de crédito.
- O reconhecimento de campos de nome, endereço, contacto e pagamento abrange mais tipos de formulários utilizados na prática.
- Foi melhorado o preenchimento automático de formulários em inglês, hebraico e árabe, com etiquetas traduzidas, ordem dos campos de endereço e apresentação de perfis.
- A gestão de perfis guardados foi simplificada. Foram adicionados avatares e resumos mais claros, ecrãs sem dados e disposições adaptáveis.
- Foi adicionada a importação de dados à configuração na primeira utilização. As ações de importação aparecem quando não existem marcadores.

## macOS e Mac App Store

- Foram adicionados alvos de compilação para a Mac App Store, suporte de aprovisionamento e direitos de aplicação, pacotes universais, validação e documentação de publicação.
- Foram adicionados transferências, sessões e acesso a ficheiros seguros em isolamento, assim como o tratamento de marcadores com âmbito de segurança limitado.
- Melhoraram a migração dos marcadores do Safari e o diagnóstico da migração.
- Foi adicionada integração com a escolha do navegador predefinido no macOS e uma identidade de navegador totalmente compatível com Chromium.
- Foram reforçadas a pesquisa na página, a reposição de separadores, o comportamento dos widgets e a cobertura dos testes da introdução nos pacotes para macOS.

## Melhorias no navegador e nos conteúdos multimédia

- Foi adicionada a página integrada `summer://error` para falhas de navegação.
- Melhoraram o acompanhamento de sessões multimédia e os controlos do navegador na ativação de separadores e nas alterações da navegação.
- Os atalhos de ambiente de trabalho criados pela loja são preservados nas atualizações da aplicação e iniciam a aplicação de forma mais fiável.
- Foi adicionada a área «Aplicativos e widgets» nas definições para aplicações instaladas e widgets ativos.

## Correções

- Foi corrigida a deteção de atualizações que podia assinalar uma atualização para a versão já instalada.
- Foi corrigido o contraste do ícone de preenchimento automático de palavras-passe guardadas.
- Foi corrigido o contraste das informações das aplicações Summer no tema claro. As ações principais destacadas usam uma cor de primeiro plano adaptada ao tema.
- Foram corrigidas a ordem e a apresentação de perfis de preenchimento automático em idiomas escritos da esquerda para a direita e da direita para a esquerda.
- Foram corrigidos os atalhos de ambiente de trabalho para que as instalações geridas pela loja continuem a abrir o destino certo após uma atualização.

## Desenvolvimento e publicação

- Foram documentados os contratos de definições e de widgets das aplicações Summer e alargado o esquema do manifesto.
- Foram adicionados testes específicos de cartões, perfis de preenchimento automático, widgets, definições de aplicações, CaptainWord, controlos multimédia, integração macOS, migração do Safari, política de atualização e procedimentos de publicação.
- Foi corrigida a configuração da verificação de tipos da interface de publicação, para permitir executar todas as verificações de qualidade a partir de uma cópia de trabalho limpa.
