# Power Panel: manual do utilizador

O resumo e a instalação estão no [README](../README.md). Aqui está o manual completo em português de Portugal. As imagens usam uma UPS simulada.

## O que faz e como funciona
O Power Panel lê a UPS por USB, série, SNMP ou NUT e mostra, num único esquema, o estado da rede elétrica, da bateria e da carga. Perante uma falha de energia, aplica as regras definidas e encerra o Windows de forma controlada antes de a bateria se esgotar. É local: sem conta, sem nuvem e sem telemetria. A própria aplicação usa a internet para as atualizações (procurar, descarregar e instalar) e para o relatório de problema enviado a pedido; além disso, comunica com a UPS e com os serviços configurados (correio eletrónico e regras de notificação).

## Funcionalidades

- **Desligar em segurança.** O Windows desliga sozinho quando a bateria está fraca ou a UPS deixa de responder em bateria.
- **Estado num relance.** Tomada, UPS e computador, nível da bateria, autonomia, consumo, energia e custo.
- **Avisos quando importa.** Regras de notificação por email ou HTTP/API, com atraso e limite de envios.
- **Muitos modelos de UPS.** USB HID, série (Megatec/Q1, APC Smart), SNMP (RFC 1628, APC) e NUT.
- **Histórico local** de eventos e de consumo, com limite de tamanho.
- **Privado.** Sem telemetria. As palavras-passe e os tokens ficam cifrados pelo Windows.
- **Confortável.** Tema claro e escuro, nítido a 125 % e 150 %, seis línguas.

![Estado](screenshots/pt/status.png)

## Estado, regras e histórico

O separador **Estado** mostra a tomada, a UPS e o computador, com o nível da bateria, a autonomia, o consumo, a energia e o custo. **Regras** tem as regras de desligar e de notificação. **Histórico** tem o consumo de energia e a lista de eventos.

| Regras | Histórico |
|---|---|
| ![Regras](screenshots/pt/rules.png) | ![Histórico](screenshots/pt/history.png) |

## Janela e ícone da barra

- O menu da esquerda pode ser recolhido. O estado da UPS aparece sempre no canto superior direito.
- Clicar uma ou duas vezes no ícone da barra abre a janela. O botão direito mostra o estado, Abrir, Definições e Sair.
- Com o ícone da barra, fechar a janela deixa a app a vigiar a UPS. Sem ele, a app pergunta se é para continuar a vigiar ou sair. A decisão pode ser lembrada (**Definições > Ao fechar**). O menu Iniciar volta a abrir a janela.
- Teclado: Tab muda de controlo, as setas mudam um número ou uma data, Enter confirma e Esc cancela nas caixas de diálogo.

## Definições

As definições estão no separador **Definições**: primeiro a ligação à UPS, a bateria e a energia, depois as opções da suite (arranque, tema, ícone da barra, monitorização, notificações e som). Cada uma tem um `?` com uma explicação curta. As regras de desligar e de notificação estão em **Regras**. **Repor**, **Exportar**, **Importar** e **Abrir pasta** estão no fim do separador. O ficheiro exportado não tem palavras-passe, tokens nem comunidades SNMP, nem endereço, cabeçalhos ou corpo das regras HTTP.

| Definições | Monitorização |
|---|---|
| ![Definições](screenshots/pt/settings.png) | ![Monitorização](screenshots/pt/monitoring.png) |

**Comunicar um problema** (Sobre) mostra exatamente o que sairia do computador, sem endereços, nomes, caminhos nem segredos. O relatório pode ser guardado num zip (por defeito), copiado ou aberto como novo problema no GitHub. O envio direto está desligado, a menos que seja ligado no formulário, e precisa de um token que possa criar problemas. Depois de um erro inesperado, o formulário é oferecido no arranque seguinte.

## Monitorização

O separador **Monitorização** tem o registo (nível, tamanho, número de ficheiros, retenção, abrir pasta, copiar informação de diagnóstico) e um gráfico com o CPU, a memória, o disco e a E/S de disco usados pela app, ao vivo e com até 30 dias de histórico. As cores são fixas, com uma opção para daltónicos.

## Adicionar um idioma

O idioma é escolhido no separador **Sobre**. Para adicionar um em falta:

1. **Criar idioma** grava o ficheiro inglês de referência.
2. Nesse ficheiro JSON, preencher `_code` (curto e único) e `_name` (aparece na lista) e traduzir os textos.
3. Guardar o ficheiro na pasta `lang` da pasta de configuração, ou usar **Importar idioma**. A importação aceita um ficheiro `.json` até 1 MB com as mesmas chaves do ficheiro de referência e indica porque recusa um ficheiro.

As traduções podem ser enviadas através de Issues.

## Atualizações

As atualizações estão no separador **Sobre**, que também liga à página com as outras aplicações Almighty. O separador mostra também o registo de atualizações.

A **Procura automática** está ligada por defeito. Cerca de 20 segundos após o arranque, e depois de 24 em 24 horas enquanto a aplicação corre, é pedida ao GitHub a última versão publicada. Uma versão mais recente é descarregada e instalada sem pergunta, e a aplicação fecha e volta a abrir. Condições:

- a soma de verificação do ficheiro descarregado tem de coincidir com a publicada com a versão;
- o instalador tem de estar assinado com o mesmo certificado da aplicação em execução;
- nunca com a UPS em bateria ou com um encerramento pendente.

Se não for possível instalar uma versão mais recente, uma notificação avisa. Para desligar a procura e a instalação automáticas, desmarcar **Procura automática** em **Sobre > Atualizações**.

Os botões funcionam com a opção ligada ou desligada. **Procurar agora** apenas procura uma versão nova; **Atualizar** instala a versão mais recente encontrada; **Forçar atualizar** pergunta primeiro e instala outra vez a última versão (nunca uma mais antiga).

Os pedidos vão para `api.github.com` e a descarga vem de servidores do GitHub. Levam o nome da aplicação e nenhum cookie. Não é enviado nenhum token, salvo se existir um guardado para este fim (entrada `AlmightyPowerPanel:github-token` do Gestor de Credenciais do Windows, ou um gravado por uma versão anterior); um token guardado é enviado à API do GitHub.

![Em bateria, tema escuro](screenshots/pt/on-battery-dark.png)

![Sobre](screenshots/pt/about.png)

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](../LICENSE).
