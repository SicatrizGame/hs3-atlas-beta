# HS3 Atlas Windows Beta

Acompanhe a fauna e seus avistamentos no mapa, consulte as coletas do save e compare as estatísticas de caça no Hunting Simulator 3 para Windows (Steam).

[**⬇ Baixar o HS3 Atlas Windows beta.15 (.exe)**](https://github.com/SicatrizGame/hs3-atlas-beta/releases/download/v0.1.0-beta.15/Instalar.HS3.Atlas.Windows.Beta.exe) · [Notas da versão](https://github.com/SicatrizGame/hs3-atlas-beta/releases/tag/v0.1.0-beta.15) · [Tutorial em vídeo](https://youtu.be/vmek7mkea5A)

Para instalar, baixe **somente o EXE**. Você não precisa de conta no GitHub. O Atlas baixa e verifica o arquivo .sig automaticamente nas atualizações pelo aplicativo.

> **Já usa a beta.13, a beta.14 ou outra versão com atualizador?** Feche o HS3 e vá a **Configurações → Verificar atualizações → Atualizar agora**. Ao reabrir, confira **0.1.0-beta.15** e seus registros.
>
> **Começou na beta.2?** [Veja como atualizar](#beta-2), mesmo que já tenha instalado outras versões por cima.

## O que mudou da beta.14 para a beta.15

### Manejo da fauna

Em **Manejo**, escolha a reserva e, se houver mais de uma partida, o save. A visão geral mostra a demografia da reserva. Consulte as abas de espécies, bandos e indivíduos para entender a composição da população. Dê dois cliques em um bando para localizá-lo no mapa.

- **Renovação** separa animais que entraram na leitura, abates registrados e saídas sem causa conhecida. Uma entrada, por si só, não confirma um nascimento. Uma ausência também não comprova uma morte.
- **Histórico** mostra o saldo entre leituras. Quando o jogo muda de versão, o Atlas mantém o histórico e inicia uma nova comparação.
- **Colorado** recupera vínculos de bando mesmo quando o HS3 renumera as referências no save. O Atlas distingue os bandos confirmados das áreas estimadas.

### Potencial e observações no mapa

Passe o mouse sobre um bando para ver a prévia ou clique para abrir a ficha lateral. O **potencial médio** considera os animais do grupo com potencial disponível. A **genética observada** usa os valores dos animais avistados. Confira **Animais avaliados** para saber quantos contribuíram para essa média. Passe o mouse sobre os indicadores no Manejo para consultar as explicações.

Ative **Potencial dos bandos** para comparar grupos. A legenda usa vermelho abaixo de 50%, laranja de 50% até menos de 70%, verde a partir de 70% e cinza quando faltam dados confirmados. Ao desligar a camada, suas cores personalizadas voltam. A seta de posição ganhou contorno mais fino.

### Calendário, previsão e rotina

- No rodapé do **Mapa**, consulte a hora disponível, o dia do ciclo e o clima. Com um bando selecionado, abra os avistamentos dele pelo rodapé.
- No Colorado, o ano da fauna conta desde o início da reserva, mesmo em partidas anteriores à instalação do Atlas. O calendário acompanha a virada do dia enquanto o jogo aguarda a gravação. A estimativa de idade considera a hora solar da reserva.
- Abra **Previsão** para ver os períodos em português. A janela destaca o intervalo do último save e identifica as mudanças de data.
- Em **Rotina da espécie**, simule outro horário na linha do tempo, expanda os períodos para consultar a próxima atividade conhecida e volte à hora disponível. A consulta automática tenta novamente após falhas temporárias. Horários de referência aparecem identificados.
- O **Guia** explica os indicadores e mostra os limites por sexo quando definidos pelo jogo.

### Compatibilidade com o HS3

| Versão do jogo na Steam | Instalação e coletor | Manejo e imagens de armas |
|---|---|---|
| 27503800 | Sim | Sim |
| 27227606 | Sim | Sim |
| 26804087 | Sim | Sem suporte nesta versão do jogo |

A beta.15 reconhece a atualização 27503800 e volta a gerar as imagens das armas nessa versão. O leitor do Manejo acompanha a instalação e a atualização, inclusive na migração da beta.2. Você não precisa instalar o Python separadamente.

Quem está na beta.13 pode atualizar diretamente para a beta.15. Depois da instalação, confira a versão em **Configurações** e abra **Manejo** para conferir sua partida.

<details>
<summary>Novidades anteriores da beta.14</summary>

## O que mudou da beta.13 para a beta.14

### Se você começou na beta.2

Em algumas instalações, o Atlas Windows recebia as atualizações, mas o jogo continuava carregando o coletor antigo. Por isso, o histórico podia receber o avistamento sem mostrar a confirmação no binóculo.

A beta.14 atualiza o coletor e os módulos do importador quando reconhece a instalação original. Mantém um único sincronizador e preserva o Livro de Caça de quem já o instalou. O instalador confere a cópia dos arquivos anteriores, incluindo o EXE e o pacote de interface quando presentes. Reinstalar não mistura arquivos novos com essa cópia.

### Binóculo e diagnóstico

- Aguarde a identificação do animal e pressione **T** uma vez. A confirmação **✓ Registrado no Atlas** só aparece após a gravação. Se o painel falhar, o coletor pode tentar exibir o aviso no próximo registro sem repetir a gravação anterior.
- Se a faixa não aparecer, confira o histórico antes de tentar de novo. Depois, abra **Configurações → Verificar integração**. Compare o coletor instalado com o que aparece no último log do jogo. O registro de que o aviso foi anexado ao painel não garante que ele ficou visível.
- **Copiar diagnóstico** reúne a versão, a presença do UE4SS, o estado do coletor e do aviso e as datas de alteração dos arquivos de coletas e avistamentos. O resumo omite caminhos pessoais e o texto bruto do log.

### Mapa

- **Reserva** e **Descoberta** ficam lado a lado. A barra de ações ganhou ícones. A lista mantém as silhuetas e alinha as contagens. O rodapé separa reserva, marcadores e avistamentos.
- A camada de avistamentos começa em **Vivos**. Escolha **Abatidos** ou **Vivos e abatidos** para rever outros registros. Mudar o filtro não apaga o histórico.
- No Colorado, a seta do jogador ocupa menos espaço e cresce só até 4× de zoom. O cone indica a direção quando o jogo fornece essa informação. Na visão geral, passe o mouse sobre a seta para ler **Você**.

### Avistamentos

- Abrir uma espécie, voltar à **Cronologia** ou escolher **Sem agrupamento** coloca os registros mais recentes no topo. Os nomes ficam em uma linha, com rolagem horizontal quando necessário.
- As colunas têm mais espaço, os grupos destacam as contagens e o botão de filtros avançados indica quantos estão ativos. A tabela aproveita melhor o espaço com a interface ampliada.
- A ficha mantém **Fechar** acessível e distingue a hora real da hora no jogo. As dicas explicam quando o registro contém só a faixa de potencial do binóculo. O Atlas não inventa percentuais para registros antigos.

### Coletas e troféus

- Os filtros identificados ficam em uma linha e os indicadores de peso e distância liberam espaço para a tabela.
- A ficha separa resumo do abate, critérios de pontuação, disparos, impactos e danos por órgão ou tecido. A comparação mostra brasão, reserva e identificador de cada animal lado a lado, com medalhas e pontos separados.

### Estatísticas

- **Resumo** distingue o dia do calendário da quantidade de abates e exibe os brasões das medalhas. Recordes e datas seguem o mesmo padrão nas tabelas.
- **Espécies** separa os totais por sexo. **Armas** organiza munições, espécies e distâncias. Em **Tiros**, a ficha identifica arma e munição e separa o resumo por espécie dos registros individuais.
- **Cães** distingue o total do save dos dados por cão. **Entregas** mostra a contagem após aplicar os filtros.

### Navegação, Guia e Configurações

A interface destaca a aba ativa, o foco do teclado e o tópico aberto no Guia. Configurações ganhou rolagem própria, seções para atalhos e escala e acesso à verificação de atualizações junto da versão.

### Integridade da distribuição

A compilação exige uma revisão registrada no Git, protege o instalador contra alterações durante a assinatura e confere o pacote novamente antes de gravar a assinatura do canal.

</details>

## Como instalar pela primeira vez

1. Tenha o HS3 instalado pela Steam. Feche o jogo, baixe o EXE no início desta página e execute o instalador. A beta.15 aceita as versões do jogo **26804087**, **27227606** e **27503800**.
2. Abra **HS3 Atlas Beta** pelo atalho da Área de Trabalho. Em **Configurações**, veja a versão e os caminhos do aplicativo, dos dados e dos saves. O pacote inclui o coletor de avistamentos pelo **T**. O Livro de Caça interno é separado.
3. As coletas são importadas em segundo plano, mesmo com a janela do Atlas fechada. Para repetir a importação manualmente, use **Importar coletas do save** no menu Iniciar.

Se o instalador informar que há outro coletor ou um UE4SS incompatível, ele preserva a integração existente. Não apague arquivos de outros mods. Envie a mensagem para análise.

<a id="beta-2"></a>
### Orientação para quem usa a beta.2

Feche o HS3. Se ainda usa a beta.2 original, feche também o Atlas e execute manualmente o [instalador da beta.15](https://github.com/SicatrizGame/hs3-atlas-beta/releases/download/v0.1.0-beta.15/Instalar.HS3.Atlas.Windows.Beta.exe). Se você já tem o botão de atualização, use-o normalmente. **Não é necessário passar pela beta.11.**

A migração foi testada em perfis simulados. Ela exige a instalação registrada no local padrão, um único coletor associado ao perfil e UE4SS compatível. Se houver conflito ou aviso de backup danificado, interrompa a instalação e envie a mensagem. Preserve os arquivos existentes.

Depois de atualizar, abra o jogo e faça um avistamento. Confira o histórico e a faixa abaixo do comando E. Se houver divergência, envie o resumo de **Configurações → Verificar integração → Copiar diagnóstico**.

## Como conferir os avistamentos

Com o binóculo, aguarde a identificação do animal e pressione **T**. Quando o registro for salvo, **✓ Registrado no Atlas** aparece por cerca de dois segundos abaixo de **E · Alternar rastreamento**. Se aparecer **Aguarde a identificação do animal**, espere os dados aparecerem e tente novamente. Se aparecer **Não foi possível registrar**, confira o histórico e informe a falha se ela persistir.

Abra a ficha em **Avistamentos** para comparar idade, fase e genética em **Reavistamento**. O Atlas mostra a genética e o potencial quando disponíveis e indica se o bando ainda não foi confirmado. No mapa, **Limpar destaque** restaura os filtros anteriores e mantém a posição da câmera.

## Avisos do Windows e relatos de problemas

O Windows pode mostrar **Editor desconhecido (Unknown Publisher)** porque o EXE não possui assinatura de publicador reconhecida pelo Windows. A assinatura do canal de atualização é uma verificação separada. Se o antivírus bloquear o arquivo ou indicar uma ameaça, interrompa o teste e mantenha a proteção ativa.

O [tutorial em vídeo](https://youtu.be/vmek7mkea5A) mostra uma versão anterior. Para instalar e atualizar, siga os passos desta página. Ao relatar um problema, informe a versão do Atlas, o passo em que parou e a mensagem exibida. Oculte dados pessoais da captura e não envie seus saves.
