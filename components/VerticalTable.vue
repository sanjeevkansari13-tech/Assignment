<template>
  <v-table>
    <tbody>
      <tr v-for="header in headers" :key="header.key">
        <td class="font-weight-bold custom-border">{{ header.title }}</td>
        <td>
          <component
            :is="resolveComponent(header.type)"
            v-if="header.type !== 'text'"
            v-model="editableValues[header.key]"
            :label="header.type === 'boolean' ? '' : undefined"
          >
            <template
              v-if="header.type === 'datepicker'"
              #activator="{ props }"
            >
              <v-text-field
                v-bind="props"
                :model-value="formattedDate(editableValues[header.key])"
                readonly
                variant="underlined"
                density="compact" 
                hide-details
              ></v-text-field>
            </template>
          </component>
          <span v-else>{{ editableValues[header.key] }}</span>
        </td>
      </tr>
    </tbody>
  </v-table>
</template>

<script setup>
import { ref, watch, resolveDynamicComponent } from "vue";
import { VCheckbox, VDatePicker, VTextField, VTable } from "vuetify/components";

const props = defineProps({
  headers: {
    type: Array,
    required: true,
    validator: (headers) => {
      return headers.every(
        (header) =>
          typeof header === "object" &&
          header.hasOwnProperty("title") &&
          header.hasOwnProperty("key") &&
          header.hasOwnProperty("type") 
      );
    },
  },
  values: {
    type: Object,
    required: true,
  },
});

const emit = defineEmits(["update:values"]);

const editableValues = ref(JSON.parse(JSON.stringify(props.values)));

watch(
  editableValues,
  (newValue) => {
    emit("update:values", newValue);
  },
  { deep: true }
);

const resolveComponent = (type) => {
  switch (type) {
    case "boolean":
      return VCheckbox;
    case "datepicker":
      return VDatePicker;
    default:
      return null;
  }
};

const formattedDate = (dateString) => {
  if (!dateString) return "";
  const date = new Date(dateString);
  return date.toLocaleDateString();
};
</script>

<style scoped>
.font-weight-bold {
  font-weight: bold;
}
.custom-border {
  border-right: thin solid rgba(var(--v-border-color), var(--v-border-opacity));
}
</style>
