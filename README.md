<div align="center">
  <h1>📍 Rolê Radar</h1>
  <p><strong>Onde tomar um café a menos de 1 km daqui?</strong></p>
  <p>Escolha uma categoria, defina até onde quer ir e veja o que tem por perto!</p>
  <img alt="React 19" src="https://img.shields.io/badge/React-19-202B42?style=flat-square&logo=react">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-202B42?style=flat-square&logo=javascript">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6743BC?style=flat-square&logo=vite&logoColor=white">
  <img alt="PrimeReact 11" src="https://img.shields.io/badge/PrimeReact-11-1565C0?style=flat-square">
  <img alt="Geoapify" src="https://img.shields.io/badge/Geoapify-08786B?style=flat-square">
</div>

## Como funciona:

O Rolê Radar é uma aplicação web que usa a localização do navegador para encontrar lugares próximos. Cada resultado recebe um número que aparece tanto na lista quanto no mapa. Assim, você pode conferir o endereço de um lugar e localizar o ponto correspondente sem precisar digitar outra busca.

<div align="center">| ☕ Cafés | 🍽️ Restaurantes | 🌳 Parques | 💊 Farmácias | 🛒 Supermercados | 🏛️ Museus |</div>

## Experimente uma busca:

1. Permita que o navegador acesse sua localização.
2. Escolha **Cafés** e mantenha o raio inicial de **1.000 metros**.
3. Faça a busca. O radar mostra até **20 lugares** e prioriza os mais próximos.
4. Se houver resultados, procure o **ponto azul 1** no mapa. O primeiro cartão da lista mostra os dados desse lugar. O **marcador vermelho** indica a sua posição.

Você pode ajustar o raio de **100 a 5.000 metros**, em números inteiros. O raio delimita uma área circular ao redor da sua posição. A distância exibida pode diferir do percurso a pé.

## 📸 Demonstração

### Tela inicial:

Visualização da localização do usuário e seleção da categoria e do raio de busca.

![Tela inicial](docs/inicio.png)

### Resultados da busca:

Exibição dos estabelecimentos encontrados, com marcadores numerados no mapa, endereços e distâncias.

![Resultados da busca](docs/resultados.png)

## Por dentro do radar:

O componente [App](src/components/App.jsx) obtém as coordenadas ao iniciar a aplicação e controla os estados de carregamento, erro e resultados. A busca e a geração do mapa usam dois serviços da Geoapify.

| Etapa | Implementação |
| --- | --- |
| Escolha da categoria | [Busca](src/components/Busca.jsx) valida o raio e traduz a categoria para o código da API. Por exemplo, Cafés corresponde a `catering.cafe`. |
| Consulta de lugares | O [cliente Axios](src/utils/geoapifyClient.js) consulta a Places API. O filtro `circle` delimita a área e `proximity` prioriza a proximidade. |
| Visualização | [MapaRadar](src/components/MapaRadar.jsx) monta uma imagem estática com a Static Maps API. A numeração segue a ordem dos resultados. |
| Leitura dos resultados | [Lugar](src/components/Lugar.jsx) exibe nome, endereço e distância em metros ou quilômetros. |

## Como rodar no computador:

Você vai precisar de Git, Node.js com npm, acesso à internet e um navegador com geolocalização. Os comandos abaixo funcionam no CMD, no PowerShell e no Git Bash.

### 1. Baixe o projeto e instale as dependências

```sh
git clone https://github.com/ticiaalm/Role-Radar.git
cd Role-Radar
npm install
```

### 2. Configure as chaves

Abra [src/utils/chaves.js](src/utils/chaves.js) e substitua cada ocorrência de `COLOQUE_SUA_CHAVE_AQUI` pelo valor correspondente.

| Constante | Onde obter |
| --- | --- |
| `GEOAPIFY_KEY` | Crie um projeto no [painel da Geoapify](https://myprojects.geoapify.com/) e copie a chave de API. |
| `PRIMEUI_LICENSE` | Obtenha a licença Community na [PrimeUI Store](https://primeui.store/primeui). |

O arquivo de chaves faz parte do repositório. Mantenha os valores de exemplo nos commits e confira as alterações antes de publicar. As chaves usadas pelo frontend ficam acessíveis no navegador.

### 3. Inicie a aplicação

```sh
npm run dev
```

Abra o endereço exibido pelo Vite no terminal, geralmente [http://localhost:5173](http://localhost:5173). Se a localização estiver bloqueada, altere a permissão do site no navegador e recarregue a página.

Outros comandos do projeto:

| Comando | O que faz |
| --- | --- |
| `npm run lint` | Verifica o código com ESLint. |
| `npm run build` | Gera a versão de produção em `dist/`. |
| `npm run preview` | Abre uma prévia local após o build. |

##

<sub>Desenvolvido por <a href="https://github.com/ticiaalm">Letícia Almeida Silva</a> | Projeto desenvolvido na disciplina de Programação para Dispositivos Móveis do curso de Análise e Desenvolvimento de Sistemas da FATEC Ipiranga.</sub>