# Almighty Power Panel

## Descrição curta

Vigia a UPS e desliga o Windows em segurança antes de a bateria acabar.

## Descrição

Uma UPS dá alguns minutos quando falta a energia. Sem ninguém por perto, o computador acaba por se desligar de repente quando a bateria esgota, com perda de trabalho ou ficheiros danificados. O Power Panel vigia a UPS em permanência e encerra o Windows de forma controlada quando a bateria está fraca. Guarda também um histórico, onde se vê quando faltou a energia e quanta se consumiu. Destina-se a um computador, um servidor doméstico ou um pequeno escritório com UPS.

## Funcionalidades

- Encerramento em segurança quando a bateria está fraca ou a UPS deixa de responder em bateria.
- Nível da bateria, autonomia, consumo, energia e custo num relance.
- Regras de notificação por email ou HTTP, com atraso e limite de envios.
- UPS por USB HID, porta série (Megatec/Q1, APC Smart), SNMP (RFC 1628, APC) e NUT.
- Histórico local de eventos e de consumo.
- Tema claro e escuro, nítido a 125 % e 150 %.
- Seis línguas: português, inglês, espanhol, francês, alemão e italiano.

## Privacidade

- Sem telemetria. Os dados ficam no computador.
- A aplicação liga-se apenas à UPS, aos serviços configurados para mensagens e ao GitHub para atualizações.
- Por defeito, uma versão nova é descarregada e instalada automaticamente uma vez por dia, após verificação da soma e da assinatura, nunca com a UPS em bateria. Desligar em: Sobre > Procura automática.
- As palavras-passe e os tokens ficam cifrados pelo Windows.
- O relatório de problema é mostrado antes de sair do computador, sem endereços, nomes, caminhos nem segredos. Os ficheiros anexados não são alterados.

## Requisitos

- Windows 10 ou 11. Não são necessários direitos de administrador.
- Uma UPS com USB, porta série, SNMP ou NUT.
- Uso pessoal gratuito. Todos os direitos reservados; o uso comercial não é permitido.

## Novidades na versão 0.9.2

- Um ficheiro ocupado por outro programa é tentado de novo em vez de falhar.
- Uma definição que não foi possível guardar é guardada mais tarde.
- Uma alteração do relógio do computador já não muda a hora de encerramento.
