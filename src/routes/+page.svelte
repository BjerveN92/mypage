<script>
  import Navbar from "../components/Navbar.svelte";
</script>

<main>
  <Navbar />
  <div>
    <h1>Welcome to My Page</h1>
    <p>
      Detta är en hemsida om mig själv samt min portfolio och lite av mina
      kompetenser baserat på min utbildning och självinlärning
    </p>
  </div>
</main>

<style>
  main {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100vh;
    color: white;
    text-align: center;
  }

  h1 {
    font-size: 3rem;
    margin-bottom: 1rem;
  }

  p {
    font-size: 1.5rem;
    max-width: 600px;
  }
  div {
    background-color: rgba(0, 0, 0, 0.5);
    padding: 2rem;
    border-radius: 1rem;
  }
</style>
