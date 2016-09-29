# navigation/Actions

![Actions example](https://cloud.githubusercontent.com/assets/3676032/18968105/144d11de-865e-11e6-824d-c8639f410d8f.png)

A example for use Actions.

```vue
<template>
  <actions :user="user"><actions>
</template>

<script>
  import Actions from '../components/common/navigation/Actions';
  
  export default {
    name: 'NewComponent',
    components: {
      Actions,
    }
  };
</script>
```

Props: 

```
:user -> A object with properties of a user model.
```