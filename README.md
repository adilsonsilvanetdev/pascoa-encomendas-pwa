# Páscoa Encomendas — PWA (teste com código de liberação assinado)

Versão de teste v1.1.3, publicada no GitHub Pages e na Vercel com as mesmas alterações:

- GitHub Pages: https://adilsonsilvanetdev.github.io/pascoa-encomendas-pwa/
- Vercel: https://pascoa-encomendas-pwa.vercel.app/

- Dados somente no aparelho/navegador, ligados ao endereço. Dados de um link não aparecem automaticamente no outro; levar via exportar/importar backup JSON.
- Liberação por código assinado (ECDSA P-256): o app guarda só a chave pública e confere a assinatura.
- O código é ligado ao código da instalação de cada endereço e traz status (liberado/pausado) e validade.
- Sem código válido, vencido ou pausado: consulta e exporta, mas não cadastra, edita nem importa.
- A chave privada e o gerador de códigos ficam somente com a MyTech.IA, fora deste repositório. Nunca enviar o gerador para a cliente, só o código gerado.
- Limite da versão local: não pausa à distância quem já está liberado e offline; a pausa automática é no vencimento.
