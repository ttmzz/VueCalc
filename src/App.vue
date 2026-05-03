<script setup lang="ts">

  //OBS: 1) O v-model vai capturar as mudanças nos inputs instantaneamente...
  //     2) O computed percebe que os valores mudaram e recalcula a conta na mesma hora...
  //     3) O ref é usado pra criar as variáveis para que o Vue possa observar ou seja ele faz a atualização do código calculado...

  import { ref, computed } from 'vue';

  // Criando as variáveis para os inputs
  const num1 = ref<number>(0);
  const num2 = ref<number>(0);
  const operacao = ref<string>('somar');

  // Criando uma variável computada para o resultado
  // Ela se recalcula sozinha sempre que num1, num2 ou operacao mudarem
  const resultado = computed(() => {
    const n1 = Number(num1.value);
    const n2 = Number(num2.value);

    switch (operacao.value) {
      case 'somar': return n1 + n2;
      case 'subtrair': return n1 - n2;
      case 'dividir': return n2 !== 0 ? n1 / n2 : 'Erro';
      case 'multiplicar': return n1 * n2;
      default: return 0;
    }
  })

</script>

<template>
  <div class="d-flex align-items-center justify-content-center vh-100">
    <form class="card-calculadora p-4 shadow">
      <h2 class="text-center mb-4 fw-bold titulo">Calculadora</h2>
      
      <!-- Primeiro Número Adicionado -->
      <div class="mb-3">
        <input 
          v-model="num1" 
          class="form-control form-control-lg" 
          type="number" 
          placeholder="Primeiro valor" 
          required
        >
      </div>

      <!-- Operação Aritmética -->
      <div class="mb-3">
        <select v-model="operacao" class="form-select form-select-lg text-center">
          <option value="somar">+</option>
          <option value="subtrair">-</option>
          <option value="dividir">÷</option>
          <option value="multiplicar">x</option>
        </select>
      </div>

      <!-- Segundo Número Adicionado -->
      <div class="mb-4">
        <input 
          v-model="num2" 
          class="form-control form-control-lg" 
          type="number" 
          placeholder="Segundo valor" 
          required
        >
      </div>

      <!-- Área do Resultado: Agora exibindo o resultado dinâmico -->
      <div class="text-center p-3 bg-light rounded border">
        <span class="text-muted small d-block text-uppercase">Resultado</span>
        <h3 class="mb-0 fw-bold">{{ resultado }}</h3>
      </div>
    </form>
  </div>
</template>

<style>
  body {
      background-color: #e7e5e5 !important;
      background-image: url('./noise.png') !important;
    }

  .card-calculadora {
    width: 100%;
    max-width: 400px;
    background-color: #526f8d;
    border: none;
    border-radius: 15px;
    padding: 30px;
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
  }

  .titulo {
    color: #ffffff;
    letter-spacing: 1px;
  }

  .form-control, .form-select {
  background-color: #f8f9fa;
  border: 2px solid transparent;
}

.form-control:focus {
  background-color: #ffffff;
  border-color: #3498db;
  box-shadow: none;
}
</style>
