<script setup>
import { ref, computed } from 'vue'

const pedido = ref({
  cliente: '',
  items: []
})

const agregarItem = () => {
  pedido.value.items.push({
    id: crypto.randomUUID(),
    producto: '',
    precio: 0,
    cantidad: 0,
    cantidadTocada: false,
    precioTocado: false
  })
}
const eliminarItem = (index) => {
  pedido.value.items.splice(index, 1)
}

// Evalúa si precio y cantidad de un plato son mayores a 0
const esPrecioInvalido = (precio) => precio <= 0
const esCantidadInvalida = (cantidad) => cantidad <= 0

// Permite deshabilitar el botón si es que el formulario está inválido
const isDisabled = computed(() => {
  if (pedido.value.items.length === 0) return true

  // .some() -> devuelve un booleano al evaluar todos los elementos del array con una condicion
  return pedido.value.items.some(item => esPrecioInvalido(item.precio) || esCantidadInvalida(item.cantidad))
})

const totalPedido = computed(() => {
  if (pedido.value.items.length) {
    return pedido.value.items.reduce((acumulador, plato) => {
      return acumulador + (plato.precio * plato.cantidad)
    }, 0)
  }
})

const handleEnviarPedido = () => {
  console.log('%c--- Resumen del pedido ---', 'background-color:teal; color:white; border-radius: 4px')
  console.log('Platos en el pedido:')
  console.table(pedido.value.items)
  console.log('%c--- Precio final ---', 'background-color:green; color:white; border-radius: 4px')
  console.log(totalPedido.value)
}
</script>

<template>
  <main class="container my-4">
    <h1>Sistema de creación de pedidos</h1>

    <button type="button" class="btn btn-secondary my-2" @click="agregarItem">Añadir plato</button>

    <form @submit.prevent="handleEnviarPedido">
      <div class="row row-cols-1 row-cols-md-3 row-cols-lg-4 row-cols-xl-6 g-2">
        <div v-for="(item, index) in pedido.items" :key="item.id" class="col">
          <div class="border rounded p-4">
            <div class="mb-3">
              <label class="form-label" :for="`prod-${item.id}`">Producto</label>
              <input class="form-control" type="text" :name="`prod-${item.id}`" :id="`prod-${item.id}`"
                v-model.trim="item.producto">
            </div>
            <div class="mb-3">
              <label class="form-label" :for="`cantidad-${item.id}`">Cantidad</label>
              <input class="form-control"
                :class="{ 'border border-danger': esCantidadInvalida(item.cantidad) && item.cantidadTocada }"
                type="number" :name="`cantidad-${item.id}`" :id="`cantidad-${item.id}`"
                v-model.number.lazy="item.cantidad" @blur="item.cantidadTocada = true">
              <p class=" text-danger" v-if="esCantidadInvalida(item.cantidad) && item.cantidadTocada">⚠︎ Cantidad debe
                ser mayor a 0</p>
            </div>
            <div class="mb-3">
              <label class="form-label" :for="`precio-${item.id}`">Precio</label>
              <input class="form-control"
                :class="{ 'border border-danger': esPrecioInvalido(item.precio) && item.precioTocado }" type="number"
                :name="`precio-${item.id}`" :id="`precio-${item.id}`" v-model.number.lazy="item.precio"
                @blur="item.precioTocado = true">
              <p class="text-danger" v-if="esPrecioInvalido(item.precio) && item.precioTocado">⚠︎ Precio debe ser mayor
                a 0</p>
            </div>
            <div class="mb-3">
              <button class="btn btn-danger" @click="eliminarItem(index)">Eliminar</button>
            </div>
          </div>
        </div>
      </div>
      <div class="my-3">
        <button type="submit" class="btn btn-success" :disabled="isDisabled" :aria-disabled="isDisabled">Enviar
          Pedido</button>
      </div>
    </form>
  </main>
</template>

<style scoped></style>
