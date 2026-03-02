<script lang="ts" setup>
import { onMounted, ref } from "vue";
import type { User, UsersDTO } from "@/types";
import Paper from "@/components/Paper.vue";

const user = ref<User | null>(null);
const loading = ref<boolean>(false);
const errorMessage = ref<string | null>(null);

const getUser = () => {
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
      user.value = data.users[0] ?? null;
    })
    .catch((error: unknown) => {
      errorMessage.value = (error as Error).message;
    })
    .finally(() => {
      loading.value = false;
    });
};
onMounted(getUser);
</script>

<template>
  <div v-if="user?.gender == 'male'">
    <img src="/public/images/male_profile.png" alt="male" />
  </div>
  <div v-if="user?.gender == 'female'">
    <img src="/public/images/female_profile.png" alt="female" />
  </div>
  <!-- отрисовывать первого доступного пользователя -->
  <!-- реализовать в соответствии с макетом (1.5 балла) -->
  <!-- бонус: рисовать аватарку (fe)male_profile.png в зависимости от пола (0.5 балла) -->

  <article v-if="user" class="profile-list">
    <Paper class="user-card">
      <span>
        Username: {{ user.username }}
      </span>
    </Paper>
    <Paper class="user-card">
      <span>
        Firstname: {{ user.firstName }}
      </span>
    </Paper>
    <Paper class="user-card">
      <span>
       Lastname: {{ user.lastName }}
      </span>
    </Paper>
    <Paper class="user-card">
      <span>
        Gender: {{ user.gender }}
      </span>
    </Paper>
    <Paper class="user-card">
      <span>
       Email: {{ user.email }}
      </span>
    </Paper>
  </article>
</template>
<style scoped>
.user-card {
  padding: 16px;
  margin: 16px;
  background: white;
  border-radius: 8px;
}
</style>
