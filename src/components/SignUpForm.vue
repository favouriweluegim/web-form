<template>
  <form @submit.prevent="handleSubmit">
    <label>Email</label>
    <input type="email" required v-model="email"/>
    <label>Password</label>
    <input type="password" required v-model="password"/>
    <div v-if="passwordError">{{ passwordError }}</div>
    <label>Role:</label>
    <select v-model="role">
        <option value="developer">Web developer</option>
        <option value="designer">Web designer</option>
    </select>
    <label>Skills:</label>
    <input type="text" v-model="tempskill" @keyup.alt="addSkill"/>
    <div v-for="skill in skills" :key="skill" class="pill">
      <p @click="deleteSkill(skill)">  {{ skill }} </p>
    </div>

 

    <div class="term">
        <input type="checkbox" v-model="term" required/>
        <label>Accept terms and conditions</label>
    </div>

    <div class="submit">
        <button> Create new account</button>
        </div>
    
  </form>
</template>
 
<script>
export default {
data(){
    return{
        email:'',
        password:'',
        role:'',
        term: false,
        tempskill:'',
        skills:[],
        passwordError:''
    }
},
methods:{
    addSkill(e){
        if(e.key === ',' && this.tempskill){
            if(!this.skills.includes(this.tempskill)){
            this.skills.push(this.tempskill)
            }
            this.tempskill=''
        }
    },
    deleteSkill(skill){
        this.skills = this.skills.filter((item) =>{
            return skill !== item
        })
    },
    handleSubmit(){
        this.passwordError = this.passwordError.length ? ''
        : ' password must be atleast 6 char'
    }

}
}
</script>

<style>
form{
    max-width: 420px;
    margin: 10px auto;
    background: white;
    text-align: left;
    padding: 40px;
    border-radius: 10px;
}
label{ 
    color: #aaa;
    display: inline-block;
    margin: 25px 0 15px;
    font-size: 0.6em;
    text-transform: uppercase;
    letter-spacing: 1px;
    font-weight: bold;
}
input, select{
    display: block;
    padding: 10px 6px;
    width:100%;
    box-sizing: border-box;
    border:none;
    color: #555;
    border-bottom: 1px solid #ddd

}
.term{
    margin-top: 10px;
}
input[type="checkbox"]{
    display: inline-block;
    width:16px;
    margin: 0 10px 0 0;
    position: relative;
    top: 4px;
}
.pill{
    display: inline-block;
    margin:20px 10px 0 0;
    padding: 6px 12px;
    border-radius:20px;
    background: #eee;
    font-size: 12px;
    color:#777;

}
button{
    background: #0b6dff;
    border: 0;
    padding: 10px 20px;
    margin-top: 20px;
    color: white;
    border-radius: 20px;
}
.submit{
    text-align:center;
}
</style>