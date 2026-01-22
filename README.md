Ejecutar los siguientes comando en cmd:
```bash
npm create vite@latest mi-pokedex -- --template react
cd mi-pokedex
npm install
```
Copia y pega este código en src/App.jsx:

```jsx
import { useState, useEffect } from 'react';
import './App.css';

function App() {
  // Estado para guardar la lista de pokemones
  const [pokemonList, setPokemonList] = useState([]);
  // Estado para la paginación (URL de la siguiente página)
  const [nextUrl, setNextUrl] = useState('');
  // Estado de carga
  const [loading, setLoading] = useState(true);

  // Función para obtener datos de la API
  const fetchPokemon = async (url) => {
    setLoading(true);
    try {
      const response = await fetch(url);
      const data = await response.json();
      
      // Añadimos los nuevos pokemon a la lista existente
      setPokemonList((prev) => [...prev, ...data.results]);
      setNextUrl(data.next);
    } catch (error) {
      console.error("Error cargando pokemon:", error);
    } finally {
      setLoading(false);
    }
  };

  // useEffect se ejecuta al montar el componente (primera carga)
  useEffect(() => {
    fetchPokemon('https://pokeapi.co/api/v2/pokemon?limit=20');
  }, []);

  // Función auxiliar para obtener el ID desde la URL del pokemon
  // La API devuelve: "https://pokeapi.co/api/v2/pokemon/1/" -> ID es 1
  const getPokemonId = (url) => {
    const parts = url.split('/');
    return parts[parts.length - 2];
  };

  return (
    <div className="app-container">
      <header>
        <h1>⚡ Mi Pokédex React</h1>
      </header>

      <div className="pokemon-grid">
        {pokemonList.map((pokemon, index) => {
          const id = getPokemonId(pokemon.url);
          // Usamos la URL oficial de las imágenes de arte de Pokemon
          const imgUrl = `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/${id}.png`;

          return (
            <div key={`${id}-${index}`} className="pokemon-card">
              <div className="img-container">
                <img src={imgUrl} alt={pokemon.name} loading="lazy" />
              </div>
              <div className="info">
                <span className="number">#{id}</span>
                <h3>{pokemon.name}</h3>
              </div>
            </div>
          );
        })}
      </div>

      {loading && <p className="loading-text">Cargando...</p>}

      {nextUrl && !loading && (
        <button className="load-more" onClick={() => fetchPokemon(nextUrl)}>
          Cargar más
        </button>
      )}
    </div>
  );
}

export default App;

```

Copia y pega este código en src/App.css

```css
/* Reset básico */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f0f2f5;
  color: #333;
}

.app-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  text-align: center;
}

header h1 {
  margin-bottom: 30px;
  color: #ffcb05; /* Amarillo Pokemon */
  text-shadow: 2px 2px #3b4cca; /* Azul Pokemon */
  font-size: 3rem;
}

/* Grid responsiva para las tarjetas */
.pokemon-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

/* Diseño de la tarjeta */
.pokemon-card {
  background: white;
  border-radius: 15px;
  padding: 20px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  transition: transform 0.2s, box-shadow 0.2s;
  cursor: pointer;
  text-transform: capitalize;
}

.pokemon-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 15px rgba(0,0,0,0.15);
}

.img-container {
  background-color: #f8f9fa;
  border-radius: 50%;
  margin-bottom: 15px;
}

.pokemon-card img {
  width: 100%;
  height: auto;
  display: block;
}

.number {
  color: #999;
  font-size: 0.9rem;
  font-weight: bold;
}

.info h3 {
  margin-top: 5px;
  color: #333;
}

/* Botón Cargar Más */
.load-more {
  background-color: #3b4cca;
  color: white;
  border: none;
  padding: 12px 30px;
  font-size: 1.1rem;
  border-radius: 25px;
  cursor: pointer;
  transition: background 0.3s;
}

.load-more:hover {
  background-color: #2a3690;
}

.loading-text {
  font-size: 1.2rem;
  color: #666;
  margin: 20px 0;
}

```
Inicia la aplicacion
```bash
npm run dev
```
