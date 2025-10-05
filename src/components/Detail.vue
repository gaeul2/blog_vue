<script>
export default {
  name: "Detail",
  data(){
    return{

      // blogNotes : [...blogNotes]
    }
  },
  props: {
    // id : Number,
    blogNotes : Object,
  },
}
</script>

<template>
  <div class="container-sm">
    <table class="table">
      <colgroup>
        <col>
        <col>
      </colgroup>
      <tbody>
        <tr>
          <td colspan="2">
            <h4>{{blogNotes[$route.params.id].title}}</h4>
          </td>
        </tr>
        <tr>
          <th>날짜</th>
          <td>{{blogNotes[$route.params.id].date}}</td>
        </tr>
        <tr>
          <th>내용</th>
          <td>
           <pre>{{blogNotes[$route.params.id].content}}</pre>
          </td>
        </tr>
      </tbody>
    </table>

    <p></p>

  </div>
</template>

<style scoped>

</style>