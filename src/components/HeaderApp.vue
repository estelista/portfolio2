<script setup>

</script>

<template>
 
    <header>
        <nav>
            <ul>
                <li class="atual">
                    <RouterLink to="/">Home</RouterLink>

                </li>
                <li>
                   <RouterLink to="/about">About</RouterLink>
                </li>
                <li>
                    <RouterLink to="/projects">Projects</RouterLink>
                </li>
                <li>
                    <RouterLink to="/gallery">Gallery</RouterLink>
                </li>
                <li>
                    <RouterLink to="/connect">Connect</RouterLink>
                </li>
                

            </ul>
        </nav>
    </header>

</template>

<style scoped>
header{
    padding: 30px;
}

header ul{
    display: flex;
    justify-content: center;
    list-style: none;
    background-color: white;
    border: 1px solid lightgray;
    border-radius: 30px;
    padding: 5px;
    width: fit-content;
    margin: 0 auto;
}

header li{
    padding: 8px 15px;
}

header a{
    text-decoration: none;
    color: black;
}

header .router-link-active {
    background-color: black;
    border-radius: 20px;
    padding: 8px 15px;
}

header .router-link-active {
    color: white;
}
</style>
