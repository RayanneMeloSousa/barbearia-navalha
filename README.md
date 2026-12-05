# Barbearia Navalha

Site ilustrativo de uma barbearia fictícia, em estilo de revista. Feito só com HTML, CSS e JavaScript, sem dependências. Pode ser usado livremente como template.

## O que tem

- Agenda de horários com os próximos dias e datas futuras (até 60 dias), respeitando o horário de funcionamento
- Formulário de agendamento com máscara de WhatsApp e limite de um agendamento ativo por número
- Galeria de cortes em carrossel, com link para agendar cada corte
- Cardápio de serviços, equipe, horário de funcionamento e endereço
- Layout responsivo (celular, tablet e computador) e tema escuro automático

## Como usar como template

- Textos, serviços, preços, barbeiros e cortes ficam em listas no fim do `index.html` (`services`, `barbers`, `cuts`, `hours`).
- Troque as fotos mantendo os nomes dos arquivos: `foto.webp` (destaque), `caio.jpg`, `diego.jpg`, `joao.jpg` (equipe) e a pasta `cortes/`.
- As cores ficam nas variáveis do início do `<style>`.

## Limitações

O agendamento é só demonstração: os horários ocupados são de exemplo e as reservas ficam salvas apenas no navegador de quem usa. Para uso real, ligue o formulário a um sistema de agenda.

Todo o conteúdo (nomes, endereço, telefone, preços, depoimento) é fictício.
