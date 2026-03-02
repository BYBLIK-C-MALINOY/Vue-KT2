<script lang="ts" setup>
import { ref, onMounted } from "vue";
import type { User, UsersDTO } from "@/types";
import Typography from "@/components/Typography.vue";
import Paper from "@/components/Paper.vue";

const users = ref<User[]>([]);
const offset = ref<number>(0);
const loading = ref<boolean>(false);
const errorMessage = ref<string | null>(null);
const ShowMoreButton = ref<boolean>(true);

const getUsers = (limit: number) => {
  const url = "http://localhost:5173/data/users.json";
  loading.value = true;
  errorMessage.value = null;

  fetch(url)
    .then<UsersDTO>((response) => {
      if (!response.ok) {
        throw new Error("Сетевая ошибка");
      }
      return response.json();
    })
    .then((data: UsersDTO) => {
      const newUsers = data.users.slice(offset.value, offset.value + limit);
      users.value = [...users.value, ...newUsers];

      if (newUsers.length < 5) {
        ShowMoreButton.value = false;
      }
      offset.value += limit;
    })
    .catch((error: unknown) => {
      errorMessage.value = (error as Error).message;
    })
    .finally(() => {
      loading.value = false;
    });
};

onMounted(() => getUsers(5));
</script>

<template>
  <Typography type="h1" content="Users" />
  <div v-show="loading">
    <!-- добавить спиннер (через background-image на диве) -->
    <!-- ... или через img с svg-иконкой (0.5 балла) -->
    <!-- бонус: плюс 0.5 балла за анимацию спиннера -->
  </div>
  <article>
    <Paper v-for="user in users" :key="user.id" class="user-list">
      <span>
        {{ user.firstName }}
        {{ user.lastName }}
        {{ user.maidenName }}
      </span>
      <span class="email">{{ user.email }}</span>
    </Paper>
    <Paper v-if="ShowMoreButton" class="load-more">
      <button @click="getUsers(5)" :disabled="loading" class="load-more">
        Load more... (Кнопка!!!!)
      </button>
    </Paper>
  </article>
</template>

<style scoped>
button {
  width: 100%;
  border: 0;
  cursor: pointer;
  padding: 12px;
  background: none;
  border-radius: 8px;
}

.user-list {
  padding: 16px;
  margin: 16px;
  background: white;
  border-radius: 8px;
}

.email {
  color: gray;
  font-size: 0.9em;
  margin-left: 50px;
}
</style>
