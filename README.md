# HS3 Atlas Windows Beta

Acompanhe seus avistamentos no mapa, consulte as coletas do save e compare as estatísticas de caça no Hunting Simulator 3 para Windows (Steam).

[**⬇ Baixar o HS3 Atlas Windows beta.13 (.exe)**](https://github.com/SicatrizGame/hs3-atlas-beta/releases/download/v0.1.0-beta.13/Instalar.HS3.Atlas.Windows.Beta.exe) · [Notas da versão](https://github.com/SicatrizGame/hs3-atlas-beta/releases/tag/v0.1.0-beta.13) · [Tutorial em vídeo](https://youtu.be/vmek7mkea5A)

Para instalar, baixe **somente o EXE**. Você não precisa de conta no GitHub. O Atlas baixa e verifica o arquivo .sig automaticamente nas atualizações pelo aplicativo.

> **Já usa a beta.12?** Feche o HS3 e vá em **Configurações → Verificar atualizações → Atualizar agora**. Quando o Atlas reabrir, confira se aparece **0.1.0-beta.13** e se seus registros estão lá.
>
> **Ainda usa a beta.2 ou migrou dela para a beta.11?** [Leia a orientação para a beta.2](#beta-2) antes de baixar ou atualizar.

## O que mudou na beta.13

### Avistamentos e mapa

**A lista agora abre em Vivos.** Para rever todo o histórico, escolha **Filtros avançados → Situação → Vivos e abatidos**. O filtro apenas oculta animais com morte ou abate registrado. Você também pode selecionar **Abatidos** para ver só esses animais.

- **Filtros avançados** reúne sexo, idade, fase de vida, potencial genético, bando e situação. A busca, a reserva, a região e o período ficam à vista.
- Em **Agrupar por**, clique em qualquer ponto da linha para abrir ou recolher o grupo. A seta mostra o estado, o grupo aberto ganha destaque oliva e o número à direita acompanha os filtros.
- No **Mapa**, passe o mouse sobre a silhueta de um avistamento. O cartão mostra espécie, sexo, idade, fase de vida, genética atual, potencial genético, data e hora, conforme os dados disponíveis. O selo **Abatido** aparece quando há registro. Se houver vários avistamentos, o cartão usa o registro associado à posição do marcador. Clique para abrir a ficha completa.

### Coletas e pelagens raras

Em **Coletas → Cronologia** ou **Por espécie**, depois de abrir uma espécie, filtre por **Fase de vida** ou **Pele rara**. A opção reúne animais albinos, melânicos, malhados e variantes de evento identificados no save. Registros sem essa informação ficam separados. Se a lista ficar vazia, confira os outros filtros antes de concluir que não há pelagens raras.

### Estatísticas e Guia

- **Armas** ganhou cartões com a imagem da arma, total de coletas, até três munições e espécies mais frequentes, distância média e tiro mais distante. Clique no recorde para abrir a coleta correspondente.
- Em **Ver coletas**, a ficha mostra tabelas separadas de munições e espécies e o histórico em largura total. Abra uma coleta ou volte em **Todas as armas** sem perder os filtros.
- Na primeira abertura de **Armas**, aguarde enquanto o Atlas gera as imagens em segundo plano a partir do HS3 instalado. Funciona com o jogo fechado e sem o Livro de Caça interno. O Atlas reutiliza as imagens, tenta recriar as danificadas e mostra a mira quando a imagem está indisponível.
- **Entregas** reconhece mais silhuetas de registros antigos, incluindo urso-negro, raposa-vermelha, veado-de-cauda-branca, pato-preto-americano, ganso-canadense e coelho-de-cauda-de-algodão.
- O **Guia** explica os novos filtros, o cartão do mapa e o alcance de **500 m** dos 11 chamarizes sonoros conferidos. Esse é o raio de detecção da chamada. A resposta depende da espécie e das condições do jogo.

### Sincronização e atualizações

Se a tentativa de pausar a importação falhar, o instalador tenta liberar a pausa e avisa se o Windows impedir a recuperação. Nas atualizações iniciadas a partir da beta.13, o Atlas protege o instalador contra alterações desde a verificação até o fim da instalação.

## Como instalar pela primeira vez

1. Tenha o HS3 instalado pela Steam. Feche o jogo, baixe o EXE no início desta página e execute o instalador. A beta.13 aceita as versões do jogo **26804087** e **27227606**.
2. Abra **HS3 Atlas Beta** pelo atalho da Área de Trabalho. Em **Configurações**, veja a versão e os caminhos do aplicativo, dos dados e dos saves. O pacote inclui o coletor de avistamentos pelo **T**. O Livro de Caça interno é separado.
3. As coletas são importadas em segundo plano, mesmo com a janela do Atlas fechada. Para repetir a importação manualmente, use **Importar coletas do save** no menu Iniciar.

Se o instalador informar que há outro coletor ou um UE4SS incompatível, ele preserva a integração existente. Não apague arquivos de outros mods. Envie a mensagem para análise.

<a id="beta-2"></a>
### Orientação para quem usa a beta.2

Feche o HS3 e o Atlas. Baixe manualmente o [instalador da beta.11](https://github.com/SicatrizGame/hs3-atlas-beta/releases/download/v0.1.0-beta.11/Instalar.HS3.Atlas.Windows.Beta.exe). A migração da beta.2 instalada no local padrão preserva o histórico, as preferências e o coletor antigo. **Permaneça na beta.11 se veio da beta.2.** A confirmação no binóculo depende do coletor Windows atualizado. O suporte a imagens e horários da beta.13 não substitui esse coletor antigo.

## Como conferir os avistamentos

Com o binóculo, aguarde a identificação do animal e pressione **T**. Quando o registro for salvo, **✓ Registrado no Atlas** aparece por cerca de dois segundos abaixo de **E · Alternar rastreamento**. Se aparecer **Aguarde a identificação do animal**, espere os dados aparecerem e tente novamente. Se aparecer **Não foi possível registrar**, confira o histórico e informe a falha se ela persistir.

Abra a ficha em **Avistamentos** para comparar idade, fase e genética em **Reavistamento**. O Atlas mostra a genética e o potencial quando disponíveis e indica se o bando ainda não foi confirmado. No mapa, **Limpar destaque** restaura os filtros anteriores e mantém a posição da câmera.

## Avisos do Windows e relatos de problemas

O Windows pode mostrar **Editor desconhecido (Unknown Publisher)** porque o EXE não possui assinatura de publicador reconhecida pelo Windows. A assinatura do canal de atualização é uma verificação separada. Se o antivírus bloquear o arquivo ou indicar uma ameaça, interrompa o teste e mantenha a proteção ativa.

O [tutorial em vídeo](https://youtu.be/vmek7mkea5A) mostra uma versão anterior. Para instalar e atualizar, siga os passos desta página. Ao relatar um problema, informe a versão do Atlas, o passo em que parou e a mensagem exibida. Oculte dados pessoais da captura e não envie seus saves.
