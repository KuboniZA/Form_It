<script setup lang="ts">
  import { reactive } from 'vue';
  import { useRegle } from '@regle/core';
  import { required, minLength, email } from '@regle/rules';

  const formData = reactive({
    name: '',
    email: '',
    password: ''
  });

  const rules = {
    name: {
      required
    },
    email: {
      required,
      email
    },
    password: {
      required,
      minLength: minLength(8)
    }
  };


  const { r$ } = useRegle(formData, rules);
  const handleSubmit = async () => {
    r$.$touch();

    const isValid = await r$.$validate();
    if (isValid) {
      alert('Form submitted successfully.');
    } else {
      console.log('Form has validation errors:', r$.$errors)
    }
  };

</script>

<template>
  <form @submit.prevent="handleSubmit" class="form-container">
    <div>
      <label for="name" class="input-title name">Name:</label>
      <input class="name input" type="text" v-model="formData.name" @blur="r$.name.$touch()" />
      <span v-for="error in r$.name.$errors" :key="error" class="name" style="color: red;">{{ error }}</span>
    </div>
    <div>
      <label for="email" class="input-title email">Email:</label>
      <input class="email input" type="email" v-model="formData.email" @blur="r$.email.$touch()" />
      <span v-for="error in r$.email.$errors" :key="error" class="email" style="color: red;">{{ error }}</span>
    </div>
    <div>
      <label for="password" class="input-title password">Password:</label>
      <input class="password input" type="password" v-model="formData.password" @blur="r$.password.$touch()" />
      <span v-for="error in r$.password.$errors" :key="error" class="password input" style="color: red;">{{ error }}</span>
    </div>
    <button type="submit" class="submit">SUBMIT</button>
  </form>
</template>

<style scoped>
  .form-container { height: 100vh; width: 100%; position: absolute; top: 0; left: 0; display: flex; place-items: center; justify-content: center; }
  .input-title { color: white; }
  .name { position: relative; top: -4rem; left: 25.25rem; margin: 0.5rem;}
  .password { position: relative; top: 4rem; left: -26.65rem; margin: 0.5rem;}
  .email { margin: 0.5rem; }
  .input { height: 1.5rem; width: 20rem;  }
  .submit { position: relative; top: 12rem; left: -40rem; }
</style>
