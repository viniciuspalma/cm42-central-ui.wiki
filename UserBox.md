# UserBox

![UserBox Example](https://cloud.githubusercontent.com/assets/3676032/18968921/5bfa003e-8661-11e6-8c7b-364fc4abb018.png)

A example for use UserBox.

```vue
<template>
  <user-box
    user-name="Palma Vini"
    user-initials="PV">
  </user-box>
</template>

<script>
  import UserBox from '../components/common/navigation/UserBox';

  export default {
    name: 'NewComponent',
    components: {
      UserBox,
    }
  };
</script>
```

Props:

```
user-name -> String with the name of user.
user-initials -> String with the initials of user.
```
