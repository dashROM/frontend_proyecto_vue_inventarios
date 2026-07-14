<template>
    <h1>Inicio de Sesión</h1>
    <div>
        <label for="email">Ingrese Correo electrónico:</label>
        <input v-model="credenciales.email" type="email" placeholder="Correo electrónico" />
        <br />
        <label for="password">Ingrese Password:</label>
        <input v-model="credenciales.password" type="password" placeholder="Contraseña" />
        <br />
        <button @click="funIngresar()">Ingresar</button>
    </div>
</template>

<script setup lang="ts">

    import { useRouter } from "vue-router";
    import { loginConLaravel } from "./../../services/auth.service";
    import { ref } from "vue";

    const credenciales = ref({ email: "", password: "" });

    const router = useRouter();

    async function funIngresar() {
        try {
            const resp = await loginConLaravel(credenciales.value.email, credenciales.value.password);
            console.log(resp.data);
            localStorage.setItem("access_token", resp.data.access_token);
            router.push("/admin");
        } catch (error) {
            console.error(error);
        }
    }
</script>