<script setup>
  import { ref } from 'vue';

  const selectedOption = ref('All categories');
  const options = ['All categories','Gaming','Software','Gift cards','Subscriptions','E-Learning','Charity','Mobile Games','For Adults'];

  function changeSelection(option) {
    selectedOption.value = option;
  }

</script>

<template>
  <nav class="navbar bg-black pb-lg-0 pt-lg-3">
    <div class="container row m-auto">
      <RouterLink :to="{ name: 'Home' }" class="d-flex align-items-center text-light order-1 col-3 col-lg-2 col-xl-1 p-0">
        <!-- collapse button -->
        <button class="btn p-0 d-block d-md-none" type="button" data-bs-toggle="offcanvas" data-bs-target="#offcanvasFilter" aria-controls="offcanvasFilter" style="margin-right:.2rem;">
          <span class="mdi mdi-menu text-light fs-5"></span>
        </button>
        <img class="navbar-brand object-fit-cover" alt="logo" id="logo" src="../assets/img/g2a-logo.png" />
      </RouterLink>
      <div class="searchTools d-flex order-3 order-lg-2 col-12 col-lg-6 col-xxl-8 mt-3 mt-lg-0 mb-2 mb-md-0">
        <input type="text" class="form-control bg-white px-3 py-2 text-color-gray fs-7 m-0 border-0" id="search" placeholder="What are you looking for?"/>
        <div class="dropdown d-none d-md-block">
          <button class="btn btn-body-bg dropdown-toggle fs-7 py-2 px-4 rounded-0" type="button" id="dropdownButton" data-bs-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
            {{ selectedOption }}<span class="px-2"></span>
          </button>
          <div class="dropdown-menu fs-7" aria-labelledby="dropdownButton">
            <a @click="changeSelection('All categories')" class="dropdown-item" href="#">All categories</a>
            <h6 class="dropdown-header fs-7">Categories</h6>
            <div v-for="option in options" :key="option">
              <a @click="changeSelection(option)" class="dropdown-item" href="#">{{ option }}</a>
            </div>
          </div>
        </div>
        <button type="button" class="btn btn-primary px-3 border-0" id="searchButton"><i class="bi bi-search text-white"></i></button>
      </div>
      <div class="roundButtons d-flex align-items-center justify-content-end p-0 order-2 order-lg-3 col-xxl-3 col-lg-4 col-md-6 col-8">
        <button class="languageButton btn btn-secondary text-white selectable rounded-5 fw-bold text-nowrap">
          EN <span class="fw-light">/</span> USD
        </button>
        <button class="navButton btn btn-secondary text-white selectable rounded-5 fw-bold d-flex justify-content-center align-items-center">
          <i class="bi bi-person p-0 m-0"></i>
        </button>
        <a class="text-light fs-8 fw-bold m-0 d-none d-md-block" href="#">Sign in<br>Register</a>
        <button class="navButton marginRemove btn btn-secondary text-white selectable rounded-5 fw-bold d-flex justify-content-center align-items-center">
          <i class="bi bi-heart p-0 m-0"></i>
        </button>
        <button class="navButton marginRemove btn btn-secondary text-white selectable rounded-5 fw-bold d-flex justify-content-center align-items-center">
          <i class="bi bi-cart p-0 m-0"></i>
        </button>
      </div>
      <!-- collapsing menu -->
      <div class="collapse navbar-collapse " id="navbar-links">
        <ul class="navbar-nav">
          <li>
            
          </li>
        </ul>
      </div>
    </div>
    <!-- Second row buttons -->
    <div class="d-none d-lg-block w-100 m-auto mt-3 container">
      <div class="d-flex justify-content-between g-0">
        <div class="text-center">
          <button type="button" class="pageButton allCategories btn btn-secondary border-0 fs-7 fw-bold py-2 justify-content-start d-flex m-auto"><i class="bi bi-list-ul mx-1 fs-6"></i>CATEGORIES</button>
        </div>
        <div class="text-center">
          <button type="button" class="pageButton btn btn-secondary border-0 fs-8 fw-bold py-2">Bestsellers</button>
        </div>
        <div class="text-center">
          <button type="button" class="pageButton btn btn-secondary border-0 fs-8 fw-bold py-2">CS2 Cases</button>
        </div>
        <div class="text-center">
          <button type="button" class="pageButton btn btn-secondary border-0 fs-8 fw-bold py-2">Random Keys</button>
        </div>
        <div class="text-center">
          <button type="button" class="pageButton btn btn-secondary border-0 fs-8 fw-bold py-2">Software</button>
        </div>
        <div class="text-center">
          <button type="button" class="pageButton payLess btn btn-indigo border-0 fs-8 fw-bold py-2">Pay Less with G2A Plus</button>
        </div>
      </div>
    </div>
    <!-- Modal -->
    <div class="offcanvas offcanvas-start bg-black" tabindex="-1" id="offcanvasFilter" aria-labelledby="offcanvasFilterLabel" style="width:300px;">
      <div class="offcanvas-header p-1">
        <button type="button" class="btn text-reset p-0" data-bs-dismiss="offcanvas" aria-label="Close"><i class="bi bi-x text-white fs-1 fw-bold"></i></button>
        <h5 class="offcanvas-title fs-7 fw-bold text-white" id="offcanvasFilterLabel">Categories</h5>
      </div>
      <div class="offcanvas-body p-0">
        <div>
          <div class="bg-white">
            <button type="button" class="btn btn-white bg-white rounded-0 w-100 py-2 px-3 m-0"><span class="float-start fs-7">Gaming</span><i class="bi bi-chevron-right float-end fw-bolder fs-7"></i></button>
            <button type="button" class="btn btn-white bg-white rounded-0 w-100 py-2 px-3 m-0"><span class="float-start fs-7">Mobile games</span><i class="bi bi-chevron-right float-end fw-bolder fs-7"></i></button>
            <button type="button" class="btn btn-white bg-white rounded-0 w-100 py-2 px-3 m-0"><span class="float-start fs-7">Software</span><i class="bi bi-chevron-right float-end fw-bolder fs-7"></i></button>
            <button type="button" class="btn btn-white bg-white rounded-0 w-100 py-2 px-3 m-0"><span class="float-start fs-7">Subscriptions</span><i class="bi bi-chevron-right float-end fw-bolder fs-7"></i></button>
            <button type="button" class="btn btn-white bg-white rounded-0 w-100 py-2 px-3 m-0"><span class="float-start fs-7">Gift cards</span><i class="bi bi-chevron-right float-end fw-bolder fs-7"></i></button>
            <button type="button" class="btn btn-white bg-white rounded-0 w-100 py-2 px-3 m-0"><span class="float-start fs-7">E-learning</span><i class="bi bi-chevron-right float-end fw-bolder fs-7"></i></button>
            <button type="button" class="btn btn-white bg-white rounded-0 w-100 py-2 px-3 m-0"><span class="float-start fs-7">Ready or Not</span></button>
            <button type="button" class="btn btn-white bg-white rounded-0 w-100 py-2 px-3 m-0"><span class="float-start fs-7">MAFIA: TRILOGY</span></button>
            <button type="button" class="btn btn-white bg-white rounded-0 w-100 py-2 px-3 m-0"><span class="float-start fs-7">Garena Free Fire</span></button>
          </div>
          <button type="button" class="btn btn-white w-100 m-0 fs-8 text-white bg-indigo fw-bold offcanvasButton">Pay less with G2A Plus</button>
          <button type="button" class="btn btn-white w-100 m-0 fs-8 text-white bg-software fw-bold offcanvasButton">Software</button>
          <button type="button" class="btn btn-white w-100 m-0 fs-8 text-white bg-secondary fw-bold offcanvasButton">Random Keys</button>
          <button type="button" class="btn btn-white w-100 m-0 fs-8 text-white bg-secondary fw-bold offcanvasButton">CS2 Cases</button>
          <button type="button" class="btn btn-white w-100 m-0 fs-8 text-white bg-secondary fw-bold offcanvasButton">Bestsellers</button>
        </div>
      </div>
    </div>
  </nav>
</template>

<style lang="scss" scoped>
  a{
    text-decoration: none;
  }

  #logo{
    width:100%;
  }

  #search{
    border-radius:3px 0 0 3px;
    width:100%;
  }

  #search::placeholder, #dropdownButton{
    color:rgb(161, 161, 161);
  }

  #dropdownButton{
    width:100%;
  }

  #searchButton{
    border-radius:0 3px 3px 0;
    width:15%;
  }

  .languageButton{
    margin-left:0;
    height:3rem;
    margin-right:.4rem;
    font-size:.75rem;
  }

  .navButton{
    height:3rem;
    width:3rem;
    margin:0 .4rem;
    font-size:1.25rem;
  }

  .pageButton{
    border-radius:3px 3px 0 0;
    height:40px;
  }
  
  .offcanvasButton{
    border-radius:0 0 6px 6px;
    padding:11px 5px;
    margin-bottom:1px !important;
  }

  @media (max-width:500px) {
    .languageButton{
      height:2.5rem;
      font-size:.6rem;
    }

    .navButton{
      height:2.5rem;
      width:2.5rem;
      font-size:.8rem;
    }

    .extraMargin{
      margin-left:0;
    }
  }

  @media (min-width:1200px) {
    #logo{
      width:130%;
      padding-right:20px;
    }
  }

  @media (min-width:767px){
    #search{
      border-right:solid rgb(219, 219, 219) 1px !important;
    }
  }

  @media (max-width:766px) {
    #search, #searchButton{
      padding:12px 12px 12px 16px;
    }

    #search{
      border:solid rgb(224, 224, 224) 1px !important;
    }
  }

  @media (min-width:1400px) {
    .searchTools{
      padding: 0 50px;
    }

    .pageButton{
      width:195px;
    }

    .allCategories{
      width:280px;
    }

    .payLess{
      width:210px;
    }
  }

  @media (min-width:1000px) {
    .marginRemove{
      margin-right:0;
      margin-left:12px;
    }
  }

  @media (min-width:1000px) and (max-width:1199px) {
    .pageButton{
      width:140px;
    }

    .allCategories{
      width:190px;
    }

    .payLess{
      width:160px;
    }

    #logo{
      width:85%;
    }
  }

  @media (min-width:1200px) and (max-width:1399px) {
    .pageButton{
      width:170px;
    }

    .allCategories{
      width:240px;
    }

    .payLess{
      width:170px;
    }
  }

  @media (max-width:1000px) {
    .searchTools{
      padding:0;
    }

    #logo{
      width:70%;
    }
  }

  @media (max-width:400px) {
    .navButton, .languageButton{
      margin:0 3px;
    }
  }
</style>