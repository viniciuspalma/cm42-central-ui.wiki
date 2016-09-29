# Menu

![Menu Example](https://cloud.githubusercontent.com/assets/3676032/18968710/7c20dd7a-8660-11e6-9396-57925107656c.png)

A example for use Menu.

```vue
<template>
  <menu team-name="Codeminer42"></menu>
</template>

<script>
  import Menu from '../components/common/navigation/Menu';
  
  export default {
    name: 'NewComponent',
    components: {
      Menu,
    }
  };
</script>
```

Props: 

```
team-name -> A string to show on the sidebar.
```