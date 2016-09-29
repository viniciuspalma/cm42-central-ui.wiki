# Navigation

![Navigation Example](https://cloud.githubusercontent.com/assets/3676032/18967823/17c60448-865d-11e6-9b5d-037ec24a2323.png)

A example for use Navigation.

```vue
<template>
  <navigation
    team-name="Codeminer42"
    :user="{name: 'Vinicius Palma', initials: 'VP'}">
  </navigation>
</template>

<script>
  import Navigation from '../components/common/Navigation';
  
  export default {
    name: 'NewComponent',
    components: {
      Navigation,
    }
  };
</script>
```

Props: 

```
team-name -> A string to show on the sidebar.
:user -> A object with properties of a user model.
```