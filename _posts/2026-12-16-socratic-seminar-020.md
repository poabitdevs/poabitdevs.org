---
layout: post
type: socratic
title: "Seminário Socrático 020"
luma: https://luma.com/bsjqkjd4
---

## Avisos

- **Edição de encerramento do ano:** 16/12/2026, das 19h às 22h, na [FLEXFIBRA Porto Alegre](https://www.flexfibra.com.br){:target="_blank"} (Av. Baltazar de Oliveira Garcia, 830, Loja 8 – Rubem Berta, Porto Alegre). Pauta curta, para sobrar tempo de confraternização com a comunidade. A pauta ainda pode mudar até a véspera do evento.
- Respeite a privacidade dos participantes.
- Os meetups nunca são gravados. Queremos todos à vontade para participar e discutir os assuntos programados, de forma anônima se assim o desejarem.
- Entrem no grupo do Whatsapp "[BitdevsPOA](https://chat.whatsapp.com/I9OKdMexmXVBQMHEPb2Uyp){:target="_blank"}" para receberem novidades sobre o grupo e serem notificados dos próximos encontros!
- [Curso de Bitcoin do Edil](https://www.youtube.com/watch?v=gCgdCgyHFqw&list=PLfdR3_dt2rbexb-ohbaLLzAuNAp7Ypt8u){:target="_blank"}

## Agradecimentos

- Agradecemos à [FLEXFIBRA Porto Alegre](https://www.flexfibra.com.br){:target="_blank"} por ceder gratuitamente o espaço, à [Vinteum](https://vinteum.org){:target="_blank"} pelo apoio e à [GoBTC](https://gobtc.com.br){:target="_blank"} pela organização e divulgação do evento.

## Cronograma

### Aquecimento

* [IA acha fraquezas na criptografia em uso, e governo dos EUA diz que não há ameaça imediata](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf){:target="_blank"} - Em 02/12/2026, o Escritório do Diretor Nacional de Cibersegurança (ONCD), a NSA e a CISA disseram que empresas americanas de IA revelaram descobertas que afetam a segurança de parte da criptografia em uso, avaliaram que elas não representam ameaça imediata e generalizada e pediram que governo e indústria acelerem a atualização da infraestrutura digital, citando a Ordem Executiva 14412, de junho, que acelera a transição para a criptografia pós-quântica, e, em 05/12, [Anthropic e OpenAI confirmaram](https://www.anthropic.com/news/joint-statement-cryptography){:target="_blank"} que seus pesquisadores, testando modelos ainda não lançados, acharam fraquezas na matemática de parte da criptografia que protege a internet, sem divulgar quais, e afirmaram que os achados não afetam os padrões pós-quânticos do NIST.
* [Nós de Bitcoin escritos por IA: rbitcoin 0.10 e exnode](https://github.com/rbitcoin-org/rbitcoin/releases/tag/v0.10.1){:target="_blank"} - O rbitcoin, full node em Rust cujo código próprio é escrito por IA, lançou a v0.10.0 em 29/11/2026 e, na v0.10.1, de 03/12, corrigiu um comportamento em que uma transação de taxa zero substituía outra de taxa zero, enquanto Bruno Garcia [anunciou o exnode](https://bitcoinops.org/en/newsletters/2026/12/11/){:target="_blank"}, full node experimental em Elixir construído sobre a libbitcoinkernel do Bitcoin Core 32.1, que ele descreve como em grande parte gerado por IA e não pronto para produção.

### Bitcoin L1

* [Nove desenvolvedores de Bitcoin priorizam assinaturas pós-quânticas e propõem o desenho da migração](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338){:target="_blank"} - Em 03/12/2026, [nove desenvolvedores declararam](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166){:target="_blank"}, como indivíduos, que assinaturas pós-quânticas passam a ser sua prioridade máxima, citando as descobertas mencionadas pelo governo dos EUA e afirmando não conhecer ataque concreto, com propostas prometidas até o fim de janeiro de 2027, e, em 07/12, dez desenvolvedores, os nove e mais um, publicaram um desenho de alto nível: um novo tipo de saída que compromete a raiz de uma árvore Merkle de scripts, no estilo do P2MR, com folhas de assinatura pós-quântica SHRINCS (sozinha ou híbrida com P-521 e secp256k1) e folhas de curva elíptica P-521 que um soft fork posterior poderia desativar.
* [SHRINCS vira proposta de BIP, e o BIP-360 segue em rascunho](https://github.com/bitcoin/bips/pull/2407){:target="_blank"} - Em 10/12/2026 foi aberto o PR de BIP do SHRINCS, esquema de assinatura baseado em hash e semi-stateful, ainda em revisão, enquanto o [BIP-360 (P2MR)](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki){:target="_blank"}, que remove o key path do Taproot mas não traz assinatura pós-quântica própria, segue como Draft, com outras propostas de assinatura pós-quântica (ML-DSA) também abertas sem merge.

### Segurança

* [Ledger manda mover fundos de contas Taproot assinadas com app Bitcoin antigo](https://x.com/Ledger/status/2131323321278943706){:target="_blank"} - Em 11/12/2026, depois de [alerta do desenvolvedor Robert Clarke](https://www.theblock.co/news/web3/2026-12-10-bitcoin-developer-security-warning-ledger-devices-454668){:target="_blank"} sobre endereços bc1p esvaziados, a Ledger orientou quem usa Taproot e já enviou bitcoin de um endereço com app Bitcoin anterior à 2.6.0 a tratar a conta inteira como potencialmente em risco, atualizar o app e mover os fundos para uma seed nova ou, no mínimo, para outra conta ou endereço bc1q, já que o endereço seguinte da mesma conta Taproot não basta, informando que a frase de recuperação não é afetada e que contas SegWit, legacy e Taproot que só receberam não correm risco, sem divulgar a causa técnica.
* [Anti-exfil vira proposta de BIP](https://github.com/bitcoin/bips/pull/2411){:target="_blank"} - Em 11/12/2026 foram abertos os PRs de BIP de assinatura anti-exfil para BIP340 e ECDSA e dos [campos de PSBT correspondentes](https://github.com/bitcoin/bips/pull/2412){:target="_blank"}, protocolo em que o software da carteira contribui com aleatoriedade para o nonce de cada assinatura e confere o resultado, para impedir que um dispositivo de assinatura comprometido vaze a seed por assinaturas que verificam normalmente.
