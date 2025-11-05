<script setup>
import icono1 from "/src/assets/ProfTec.svg";
import icono2 from "/src/assets/AtnPubli.svg";
import icono3 from "/src/assets/Bodeg.svg";
import icono4 from "/src/assets/Desarrollador.svg";
import icono5 from "/src/assets/ProyectoPersonal.svg";

import {ref} from "vue";
const experiencias= ref([
    {id:1, src: icono1, parrafo: "Near Tech SRL (Enero 2019 - actualidad).Dentro de la empresa me desempeño en la implementación de sistemas ERP, brindando capacitación a usuarios finales y soporte técnico para la resolución de incidentes funcionales. También realizo consultas y mantenimientos en bases de datos SQL, trabajando en conjunto con áreas contables, comerciales y técnicas para asegurar una integración eficiente del sistema en cada empresa "},
    {id:2, src: icono5, parrafo: "Proyecto personal: Portafolio Web Interactivo (2025): Desarrollo de un sitio personal con Vue, implementando componentes personalizados, animaciones y diseño responsivo. Integración de una línea de tiempo interactiva para mostrar formación y trayectoria."},
])
</script>

<template>
    <div class="card">
        <h3 class="titulo">{{ titulo }}</h3>
        <p class="fecha">{{ fecha }}</p>
        <ul class="listado">
            <li class="item" v-for="experiencia in experiencias" :key="experiencia.id">
                <p>{{ experiencia.parrafo }}</p>
            </li> 
        
        </ul>
    </div>
</template>

<style scoped>
.card {
    display: flex;
    flex-direction: column;
    padding: 2rem;
    background-color: rgb(28, 41, 52);
    border-radius: 15px;
}

.titulo {
    font-size: 1.5rem;
    color: rgb(209, 183, 148);
}

.fecha {
    font-size: 1rem;
    color: rgb(238, 152, 40);
    margin-bottom: 1rem;
}

.listado {
    display: flex;
    flex-direction: column;
}

.item {
    align-items: center;
    display: flex;
    padding: 1rem;
    gap: 1.5rem;
}
</style>