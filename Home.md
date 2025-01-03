<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Livros do Autor</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #111;
            color: #323;
            text-align: center;
        }

        header {
            background-color: #007FF;
            color: white;
            padding: 20px 0;
        }

        header h1 {
            margin: 0;
        }

        .books {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
            padding: 20px;
        }

        .book {
            background-color: white;
            border: 1px solid #ddd;
            border-radius: 10px;
            width: 300px;
            padding: 20px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        .book img {
            max-width: 100%;
            border-radius: 10px;
        }

        .book h2 {
            font-size: 1.5rem;
            margin: 10px 0;
        }

        .book p {
            font-size: 1rem;
            margin: 10px 0;
            color: #555;
        }

        .button {
            background-color: #007BFF;
            color: white;
            padding: 10px 20px;
            border-radius: 5px;
            text-decoration: none;
            font-size: 1rem;
            transition: transform 0.2s ease, background-color 0.3s ease;
            display: inline-block;
        }

        .button:hover {
            background-color: #0056b3;
            transform: scale(1.05);
        }
    </style>
</head>
<body>
    <header>
        <h1>Livros do Autor</h1>
    </header>

    <main>
        <section class="books">
            <!-- Livro 1 -->
            <div class="book">
                <img src="https://m.media-amazon.com/images/I/81HALGfBkaL._SY425_.jpg" alt="Capa do Livro 1">
                <h2>Entre Olhares e Destinos</h2>
                <p>"Entre Olhares e Destinos" é uma obra que vai muito além de um romance. Escrito por Carlos E R Nolasco, autor de sucessos como Confiança Inabalável, O Rio Não é Para Amadores e No Fio da Fé, o livro mergulha profundamente nas complexidades do amor, das relações humanas e das escolhas que definem quem somos. Com uma narrativa envolvente, o autor nos presenteia com um enredo marcado por desafios, superações e momentos emocionantes que refletem a resiliência humana.
</p>
                <a href="https://www.amazon.com.br/dp/B0DNCVCYRR" class="button" target="_blank">Comprar na Amazon</a>
            </div>

            <!-- Livro 2 -->
            <div class="book">
                <img src="https://m.media-amazon.com/images/I/71JPz9qfm3L._SY425_.jpg" alt="Capa do Livro 2">
                <h2>No Fio da Fé</h2>
                <p>Em "No Fio da Fé ", Carlos E R Nolasco conduz o leitor para a história de Isabela, uma menina questionadora, que tem um relacionamento difícil com seu pai. Uma aventura emocionante sobre o impacto da religião nos laços familiares. Ao explorar o delicado relacionamento entre pais e filhos, a obra desvenda as batalhas internas de cada personagem, divididos entre a devoção religiosa e as exigências do mundo moderno. À medida que antigas tradições e crenças são desafiadas, as conexões familiares se fortalecem ou se quebram em uma luta por aceitação, amor e compreensão. Com uma narrativa poderosa, este livro questiona até onde vai a fé e o que significa realmente acreditar. Do mesmo autor de "Confiança Inabalável: Construindo uma Autoestima Forte e Duradoura" e “O Rio Não É Para Amadores”, este é um mergulho profundo nos sentimentos mais íntimos e nas complexidades da vida familiar e espiritual.</p>
                <a href="https://www.amazon.com.br/dp/B0DQW221N7r" class="button" target="_blank">Comprar na Amazon</a>
            </div>

            <!-- Adicione mais livros aqui -->
            <div class="book">
                <img src="https://m.media-amazon.com/images/I/71v5PWfa5xL._SY425_.jpg" alt="Capa do Livro 1">
                <h2>Confiança Inabalável: Construindo uma Autoestima Forte e Duradoura</h2>
                <p>"Confiança Inabalável: Construindo uma Autoestima Forte e Duradoura" é um guia transformador que cativa todos os gêneros em busca de autodescoberta e crescimento pessoal. Este livro inspirador mergulha nas complexidades da autoestima, oferecendo ferramentas práticas e insights profundos para construir uma confiança sólida que resiste ao teste do tempo. Seja você um jovem profissional, uma mãe dedicada, uma empreendedora ambiciosa ou alguém simplesmente em busca de autoaprimoramento e respostas para dúvidas existenciais, este livro é um convite para explorar seu potencial, superar desafios e construir uma autoestima que impacta todas as áreas da sua vida. Descubra o caminho para uma confiança inabalável e uma autoestima duradoura, independentemente do estágio da vida em que você se encontra.
</p>
                <a href="https://www.amazon.com.br/dp/B0CTF38XGS" class="button" target="_blank">Comprar na Amazon</a>
            </div>

            <!-- Livro 2 -->
            <div class="book">
                <img src="https://m.media-amazon.com/images/I/71E8gR0dj6L._SY425_.jpg" alt="Capa do Livro 2">
                <h2>O Rio Não É para Amadores: Desafios e Caminhos para a Segurança Social</h2>
                <p>No coração do Rio de Janeiro, entre paisagens icônicas e um cotidiano marcado pela violência, surge uma reflexão corajosa sobre o que realmente significa segurança e paz. "O Rio Não É para Amadores" é um mergulho profundo nas raízes históricas e nas dinâmicas sociais que moldaram a cidade como uma das mais belas e desafiadoras do mundo. O autor, com experiência prática e conhecimento acadêmico, explora como políticas de segurança pública, urbanismo e inclusão social podem romper ciclos de violência, trazendo inspirações de cidades que superaram adversidades semelhantes. Este livro é um convite para reimaginar o Rio de Janeiro como uma cidade onde a beleza e a esperança caminham lado a lado com a justiça e a segurança, construídas por um esforço coletivo de governo, comunidades e cidadãos.</p>
                <a href="https://www.amazon.com.br/dp/B0DN5X8QW9https://www.amazon.com.br/dp/B0DQW221N7r" class="button" target="_blank">Comprar na Amazon</a>
            </div>
<div class="book">
                <img src="https://m.media-amazon.com/images/S/amzn-author-media-prod/cg6ht90nopmecmmfalr8142se4._SY450_CR0%2C0%2C450%2C450_.jpg" alt="Capa do Livro 2">
                <h2>Sobre o autor</h2>
                <p>Carlos Eduardo é um escritor multifacetado, pai de três filhos e marido dedicado, que tem abraçado uma jornada única em busca do conhecimento e da realização pessoal. Naturalmente apaixonado pela arte da escrita desde tenra idade, Carlos Eduardo encontrou na paternidade uma nova fonte de inspiração e motivação para expressar suas ideias e experiências por meio das palavras.

Além de sua vocação para a escrita, Carlos Eduardo é um estudante ávido e curioso. Atualmente, ele está embarcado em uma jornada de aprendizado na área da odontologia, onde busca combinar sua paixão pela ciência com seu desejo de fazer a diferença na vida das pessoas através da saúde bucal.

Enquanto equilibra as demandas de sua família, seus estudos e sua carreira acadêmica, Carlos Eduardo encontra refúgio na leitura. Os livros são seus companheiros constantes, alimentando sua mente criativa e proporcionando-lhe uma fuga bem-vinda das pressões do dia a dia.

Com uma determinação inabalável e um espírito inquisitivo, Carlos Eduardo continua a explorar novos horizontes, tanto na literatura quanto na odontologia, sempre buscando expandir seus horizontes e deixar um impacto positivo no mundo ao seu redor.

Você pode encontrar suas obras disponíveis na Amazon, onde ele compartilha suas histórias e insights com os leitores ávidos que buscam uma experiência de leitura cativante e enriquecedora.

Instagram @carlosernolasco</p>
                <a href="https://www.amazon.com.br/Carlos-E-R-Nolasco/e/B0CV4NMCPF/ref=aufs_dp_mata_dsk" class="button" target="_blank">Sobre o Autor</a>
            </div>

        </section>
    </main>
</body>
</html>
