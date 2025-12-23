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
  <form @submit.prevent="handleSubmit">
    <div>
      <label for="name">Name:</label>
      <input id="name" type="text" v-model="formData.name" @blur="r$.name.$touch()" />
      <span v-for="error in r$.name.$errors" :key="error" style="color: red;">{{ error }}</span>
    </div>
    <div>
      <label for="email">Email:</label>
      <input id="email" type="email" v-model="formData.email" @blur="r$.email.$touch()" />
      <span v-for="error in r$.email.$errors" :key="error" style="color: red;">{{ error }}</span>
    </div>
    <div>
      <label for="password">Password:</label>
      <input id="password" type="password" v-model="formData.password" @blur="r$.password.$touch()" />
      <span v-for="error in r$.password.$errors" :key="error" style="color: red;">{{ error }}</span>
    </div>
    <button type="submit">SUBMIT</button>
  </form>
</template>
