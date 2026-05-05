<script setup lang="ts">
import { onMounted, ref } from "vue";
import type Post from "./models/Post";
import http from "./http";

const posts = ref([] as Post[]);

const post = ref({} as Post);

onMounted(listarPost);

async function listarPost() {
  const response = await http.get("/produtos");
  posts.value = response.data;
}

async function cadastrarPost() {
  const response = await http.post("/produtos", post.value);
  if (response.status < 300) {
    post.value = {} as Post;
    alert("Post cadastrado com sucesso");
    listarPost();
  }
}
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <form @submit.prevent="cadastrarPost">
          <div class="mb-3">
            <label class="form-label">Título</label>
            <input class="form-control" type="text" v-model="post.nome" />
          </div>
          <div class="mb-3">
            <label class="form-label">Preço</label>
            <input class="form-control" type="text" v-model="post.preco" />
          </div>
          <div class="mb-3">
            <label class="form-label">Quantidade</label>
            <input
              class="form-control"
              type="number"
              v-model="post.quantidade"
            />
          </div>
          <button class="btn btn-primary" type="submit">Salvar</button>
        </form>
      </div>
    </div>
    <table class="table">
      <thead>
        <tr>
          <th>Id</th>
          <th>Título</th>
          <th>Preço</th>
          <th>Quantidade</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="p in posts" :key="p.id">
          <td>{{ p.id }}</td>
          <td>{{ p.nome }}</td>
          <td>{{ p.preco }}</td>
          <td>{{ p.quantidade }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped></style>
