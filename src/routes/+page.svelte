<script lang="ts">
    import Sponsors from '$lib/components/Sponsors.svelte';
    import Logo from '$lib/images/logo.svg'
    export let data;
</script>

<div class="page">
    <section class="global-wrap">
<link href="https://fonts.cdnfonts.com/css/fantasque-sans-mono" rel="stylesheet">
        <h1>HybridiSpeksi 2027 esittää:</h1>
        <img src={Logo} class="logo" alt="Aboa Terra -produktion logo" />
    </section>
    <Sponsors sponsors={data.sponsors} />
</div>


<style lang="css">

h1  {
	color: #1A0F57;
        margin: 0;
        text-align: center;
	font-family: 'Fantasque Sans Mono', sans-serif;
        font-weight: 600;
	margin-bottom: 4rem;
        @media screen and (max-width: 768px) {
            font-size: 1.4rem;
        }}
img {
	margin-bottom: 5rem;
        width: 100%;
        max-width: 70rem;
	align-items: center;
}

    .page {
        background-color: #B7C785;
	display: flex;
  	justify-content: center;
        flex-direction: column;
        align-items: center;
        gap: 1.5rem;
        padding: 2.5rem 0 7rem 0;
    }
</style>
