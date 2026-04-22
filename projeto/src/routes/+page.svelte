<script>
  // ===== ESTADO =====
  let nome = $state("");
  let raca = $state("");
  let classe = $state("");

  const racas = ["Humano", "Elfo", "Anão"];
  const classes = ["Guerreiro", "Mago", "Bardo"];

  // ===== BASE =====
  const base = {
    for: 0,
    des: 0,
    con: 0,
    int: 0,
    sab: 0,
    car: 0
  };

  // ===== BONUS DE RAÇA =====
  const bonusRaca = {
    Humano: { int: 1, for: 1, car: 1 },
    Elfo: { int: 2, des: 1, con: -1 },
    Anão: { con: 2, sab: 1, des: -1 }
  };

  // ===== BONUS DE CLASSE =====
  const bonusClasse = {
    Guerreiro: { for: 2, con: 1, des: 1 },
    Mago: { int: 2, sab: 1, des: 1 },
    Bardo: { car: 2, des: 1, sab: 1 }
  };

  // ===== ATRIBUTOS FINAIS =====
  let atributos = $derived.by(() => {
  let final = { ...base };

  if (raca && bonusRaca[raca]) {
    Object.entries(bonusRaca[raca]).forEach(([key, value]) => {
    final[key] = (final[key] ?? 0) + value;    });
  }

  if (classe && bonusClasse[classe]) {
    Object.entries(bonusClasse[classe]).forEach(([key, value]) => {
    final[key] = (final[key] ?? 0) + value;    });
  }

    return final;
  });

  // ===== HABILIDADES =====
  const habilidadeRaca = {
    Humano: "Você tem +2 em testes de iniciativa (DES)",
    Elfo: "Você tem +2 em testes de percepção (SAB) e arcanismo (INT)",
    Anão: "Você tem +2 em testes de artesanato e mineração"
  };

  const habilidadesClasse = {
    Guerreiro: [
      "Você perde 1 a menos de DES ao usar uma armadura",
      "Você ganha +1 em testes de destruição"
    ],
    Mago: [
      "Você recebe 1 slot de habilidade extra a cada nível par, sendo obrigatório para magia",
      "Você lança uma bola de fogo com +2 INT"
    ],
    Bardo: [
      "Você pode aumentar em +1 o bônus de ataque de um aliado",
      "Você pode diminuir em -1 o bônus de ataque de um oponente"
    ]
  };

  // ===== ORDEM FIXA =====
  let habilidades = $derived.by(() => {
  let lista = [];

  lista.push(habilidadeRaca[raca] ?? "-");

  if (classe && habilidadesClasse[classe]) {
    const habs = habilidadesClasse[classe];

  if (habs) {
    lista.push(habs[0]);
    lista.push(habs[1]);
  }
    } else {
      lista.push("-");
      lista.push("-");
    }

    return lista;
});

  function finalizar() {
    console.log({
      nome,
      raca,
      classe,
      atributos,
      habilidades
    });
  }
</script>

<div class="container">
  <div class="pergaminho">

    <h1>Cadastro de personagens</h1>

    <input placeholder="Nome" bind:value={nome} class="input" />

    <select bind:value={raca} class="input">
      <option value="">Raça</option>
      {#each racas as r}
        <option value={r}>{r}</option>
      {/each}
    </select>

    <select bind:value={classe} class="input">
      <option value="">Classe</option>
      {#each classes as c}
        <option value={c}>{c}</option>
      {/each}
    </select>

    <!-- HABILIDADES -->
    <div class="habilidades">
      <p><b>Habilidade 1:</b><br>{habilidades[0]}</p>
      <p><b>Habilidade 2:</b><br>{habilidades[1]}</p>
      <p><b>Habilidade 3:</b><br>{habilidades[2]}</p>
    </div>

    <!-- ATRIBUTOS -->
    <div class="atributos">
      {#each Object.entries(atributos) as [key, value]}
        <div class="attr">
          <span>{key.toUpperCase()}</span>
          <p>{value}</p>
        </div>
      {/each}
    </div>

    <button onclick={finalizar}>Finalizar</button>

  </div>
</div>

<style>
  .container {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background: #6e0d0d;
  }

  .pergaminho {
    width: 400px;
    padding: 40px;
    background-image: url('/pergaminho.png');
    background-size: cover;
    background-position: center;
    text-align: center;
  }

  .input {
    display: block;
    width: 80%;
    margin: 10px auto;
    padding: 10px;
    border-radius: 20px;
    border: none;
    background: #f3d7a7;
    text-align: center;
  }

  .habilidades {
    background: #f3d7a7;
    padding: 10px;
    border-radius: 15px;
    margin: 15px 0;
    text-align: left;
  }

  .atributos {
    background: #f3d7a7;
    padding: 10px;
    border-radius: 15px;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    margin: 15px 0;
  }

  .attr {
    text-align: center;
  }

  button {
    padding: 10px 20px;
    border-radius: 20px;
    border: none;
    background: #f3d7a7;
    cursor: pointer;
  }
</style>