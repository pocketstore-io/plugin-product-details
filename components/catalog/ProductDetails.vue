<template>
  <div class="overflow-x-auto mb-6">
    <div class="divider"></div>
    <h3 class="font-bold text-lg ml-3">Produkt Details</h3>
    <table class="table">
      <!-- head -->
      <thead>
      <tr>
        <th>Label</th>
        <th>Text</th>
      </tr>
      </thead>
      <tbody>
      <!-- row 1 -->
      <tr v-for="(detail,index) in details">
        <td class="w-xs">{{$t('product.details.'+detail.code)}}</td>
        <td>{{ detail.content }}</td>
      </tr>
      </tbody>
    </table>
    <div class="divider"></div>
  </div>
</template>

<script setup lang="ts">
import {usePocketBase} from "#imports";

const props = defineProps({
  identifier: {type: String, required: true}
});

const details = ref([]);
const pb = usePocketBase();
watch(() => props.identifier, async () => {
  details.value =
      await pb.collection("product_details").getFullList({
        filter: 'product="' + props.identifier + '"'
      });
})
</script>