# sorteio de 10 anos do PCBR

Site que fiz para o sorteio de 10 anos do [Portal Camila Brasil](https://www.instagram.com/portalcamilabr/), feito para rodar ao vivo, quase sempre na tela do celular.

**Abrir:** https://d1001.github.io/sorteio-pcbr-10anos/

É um arquivo só (`index.html`), com tudo embutido: fontes, imagens e a lista de comentários. Não depende de servidor nem de biblioteca externa.

## Como funciona

1. **A base.** São os comentários do [post do sorteio](https://www.instagram.com/p/DgvfeXLOpDw/), extraídos em 19/12/2026 às 17:29. Vale o comentário que marca exatamente 1 amigo, e cada um vira um número. Deu 6.468 entradas de 292 pessoas. Comentário sem marcação, ou marcando mais de um amigo, ficou de fora.
2. **O sorteio.** Todo número tem a mesma chance. Quem comentou mais tem mais números, como o post prometeu. Quem escolhe é o `crypto.getRandomValues` do navegador, com amostragem por rejeição para não ter viés de módulo. Nada na escolha depende de horário, nome, @ ou quantidade de comentários.
3. **O rolo.** O número sai no momento em que o botão é apertado, e fica salvo antes da animação começar. O rolo de nomes só mostra quem saiu. Se a página recarregar no meio, volta para a mesma pessoa.
4. **A conferência.** Seguir @portalcamilabr e @pcbrmidias e repostar o post não aparecem na planilha, então a gente confere ao vivo, no perfil de quem saiu, e marca no checklist. O botão de confirmar só libera com tudo marcado.
5. **Desclassificação.** Se faltar alguma regra, a pessoa sai com todos os números dela, o motivo fica registrado e sorteamos de novo entre quem sobrou.
6. **Histórico.** Cada tentativa fica numa lista, em ordem, com o link do comentário. O histórico fica salvo no navegador (localStorage) e tem um botão para reiniciar.

Tem também a busca "conferir minha participação": digita o @ ou o nome e aparece quantas entradas a pessoa tem.

## Na live

- Abra o link no **Safari ou no Chrome**. A prévia do WhatsApp e o app Arquivos do iPhone mostram a página, mas não rodam os botões.
- Use uma janela normal, não anônima, para o histórico ficar salvo.
- Faça um teste antes e depois aperte "reiniciar sorteio" no histórico.
- O histórico só existe naquele navegador, então vale gravar a tela durante a live.

## Sobre os dados

Os nomes, os @ e os links são dos comentários públicos do post. 132 pessoas (329 entradas) vieram sem @ na extração; elas participam normalmente e aparecem com o nome e o link do comentário para conferir.

---

Feito por Eduardo Giacomolli · [github.com/d1001](https://github.com/d1001)
