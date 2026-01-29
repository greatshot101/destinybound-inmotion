<nav class="navbar" style="border-radius: 30px; background-color: #333; overflow: hidden; padding: 15px;">
    <a href="/" class="nav-link" style="color: white; text-decoration: none; margin-right: 20px; font-size: 18px;">Home</a>
    <a href="/characters" class="nav-link" style="color: white; text-decoration: none; margin-right: 20px; font-size: 18px;">characters</a>
</nav>


<script>
  console.log("loaded");

  /**
	 * @param {string} url
	 */
  async function getvalue(url) {
    const res = await fetch(`https://www.dnd5eapi.co/api/2014/${url}`);
    const data = await res.json();
    console.log(data);
  }
</script>

<button on:click={() => getvalue("classes")}>
  Get Classes
</button>
