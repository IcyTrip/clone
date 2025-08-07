<script setup>

</script>

<template>
    <div>
        <div class="container">
            <div class="row d-flex mx-5 my-4">
                <h1 class="choosePlatform fs-3 fw-bold col-4">Choose your platform</h1>
                <ul class="col-12 col-md-8 m-auto list-unstyled d-flex gap-3 gap-sm-4 gap-md-5 justify-content-center">
                    <li><i class="bi bi-display fs-4"></i><span>PC</span></li>
                    <li><i class="bi bi-xbox fs-4"></i><span>Xbox</span></li>
                    <li><i class="bi bi-playstation fs-4"></i><span>Playstation</span></li>
                    <li><i class="bi bi-nintendo-switch fs-4"></i><span>Nintendo</span></li>
                </ul>
            </div>
            <div class="buttonContainer d-flex justify-content-center">
                <button type="button" id="btnFirst" class="filterButton btn btn-body-bg fw-bold fs-7">Bestsellers</button>
                <button type="button" class="filterButton btn btn-body-bg rounded-0 fw-bold fs-7">Random Keys</button>
                <button type="button" class="filterButton btn btn-body-bg rounded-0 fw-bold fs-7">Upcoming games</button>
                <button type="button" class="filterButton fireBtn btn btn-body-bg rounded-0 fw-bold fs-7 p-1"><div class="d-flex align-items-center"><img src="../assets/img/fire.png" class="object-fit-cover fireImg" style="width:35px; height:35px;"><span>Discover something new!</span></div></button>
                <button type="button" class="filterButton btn btn-body-bg rounded-0 fw-bold fs-7">Trending categories</button>
                <button type="button" class="filterButton btn btn-body-bg rounded-0 fw-bold fs-7">Software</button>
                <button type="button" class="filterButton btn btn-body-bg rounded-0 fw-bold fs-7">Gaming gift cards</button>
                <button type="button" class="filterButton btn btn-body-bg rounded-0 fw-bold fs-7">Most popular game keys</button>
                <button type="button" id="btnLast" class="filterButton btn btn-body-bg fw-bold fs-7">Game Accounts</button>
            </div>
            <div class="bestSellers d-xxl-block d-none mt-5 px-3 m-auto mx-5">
            <div class="d-flex justify-content-between">
                <h2 class="fw-bold fs-5">Bestsellers</h2>
                <button type="button" class="pcBtn btn btn-primary d-flex justify-content-center align-items-center text-white fs-8 fw-bold px-4 py-0 rounded-2">Discover all</button>
            </div>
            <p class="fw-bold text-darkgray fs-7 lh-sm">
                The hottest items on our marketplace - discover what captured our users' hearts!
            </p>
        </div>
        </div>
        <div class="bestSellers d-xxl-none mt-5 px-3 m-auto">
            <div class="d-flex justify-content-between">
                <h2 class="fw-bold fs-5">Bestsellers</h2>
                <button type="button" class="mblBtn btn btn-primary d-flex justify-content-center align-items-center p-2"><i class="bi bi-chevron-right text-white"></i></button>
            </div>
            <p class="fw-bold text-darkgray fs-7 lh-sm">
                The hottest items on our marketplace - discover what captured our users' hearts!
            </p>
        </div>
    </div>
</template>

<style lang="scss" scoped>
    @media (max-width:1399px) {
        .buttonContainer{
            display:none !important;
        }

        .choosePlatform{
            display:none !important;
        }
    }

    @media(min-width:1400px){
        li{
            padding:0 5px;
        }
    }

    li{
        display:flex;
        align-items:center;
        border-radius:5px;
        text-align:center;
    }

    li:hover{
        cursor:pointer;
        background-color:rgb(244, 244, 244);
    }

    li i{
        margin-right:5px;
    }

    li span{
        font-size:0.9rem;
    }

    #btnFirst{
        border-radius:10px 0 0 10px;
    }

    .filterButton{
        width:130px;
        padding:10px;
        height:75px;
        border:1px solid rgb(226, 226, 226);
        border-right:0;
    }

    #btnLast{
        border-radius:0 10px 10px 0;
        border-right:1px solid rgb(226, 226, 226);
    }

    .fireBtn:hover .fireImg{
        filter:brightness(0.95);
    }

    .mblBtn{
        width:26px;
        height:26px;
    }

    .pcBtn{
        height:26px;
    }

    .bi-chevron-right{
        font-size:.5rem;
    }
</style>