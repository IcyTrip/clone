<script setup>

</script>

<template>
    <div class="container">
        <div class="cardContainer d-flex flex-nowrap gap-3 gap-md-4">
            <div class="card rounded-4 border-0" id="card1">
                <div class="w-100 p-3 p-md-4 text-white mt-auto">
                    <div class="status bg-preorder rounded-5 text-center fs-8 fw-bold d-inline-block mb-2">PREORDER</div>
                    <h1 class="fs-3 m-0">MAFIA: THE OLD COUNTRY</h1>
                    <p class="m-0 fs-7">Steam &#8226; Global &#8226; Key</p>
                </div>
            </div>
            <div class="card rounded-4 border-0" id="card2">
                <div class="w-100 p-3 p-md-4 text-white mt-auto">
                    <div class="status bg-promo rounded-5 text-center fs-8 fw-bold d-inline-block mb-2">PROMO</div>
                    <h1 class="fs-3 m-0">ADVENTUROUS AUGUST</h1>
                    <p class="m-0 fs-7">Discover Hidden Gaming Treasures</p>
                </div>
            </div>
            <div class="card rounded-4 border-0" id="card3">
                <div class="w-100 p-3 p-md-4 text-white mt-auto">
                    <div class="status bg-bestseller rounded-5 text-center fs-8 fw-bold d-inline-block mb-2">BESTSELLER</div>
                    <h1 class="fs-3 m-0">READY OR NOT</h1>
                    <p class="m-0 fs-7">Steam &#8226; Global &#8226; Key</p>
                </div>
            </div>
            <div class="card rounded-4 border-0" id="card5">
                <div class="w-100 p-3 p-md-4 text-white mt-auto">
                    <div class="status bg-promo rounded-5 text-center fs-8 fw-bold d-inline-block mb-2">PROMO</div>
                    <h1 class="fs-3 m-0">FIRST APP PURCHASE?</h1>
                    <p class="m-0 fs-7">Save 15% with the APP15 code</p>
                </div>
            </div>
            <div class="card rounded-4 border-0" id="card4">
                <div class="w-100 p-3 p-md-4 text-white mt-auto">
                    <div class="status bg-bestseller rounded-5 text-center fs-8 fw-bold d-inline-block mb-2">BESTSELLER</div>
                    <h1 class="fs-3 m-0">FIND YOUR PERFECT GIFT HERE!</h1>
                    <p class="m-0 fs-7">These top items are trending now and make perfect gifts!</p>
                </div>
            </div>
        </div>
    </div>
</template>

<style lang="scss" scoped>
    @media (min-width:1400px) {
        .cardContainer{
            justify-content:center;
        }

        .card{
            height:430px;
            width:21%;
        }

        .card:hover{
            transform:scale(1.05);
            box-shadow:2px 2px 10px rgb(180, 180, 180);
        }

        #card5{
            display:none;
        }
    }
    @media (max-width:1399px) {
        .cardContainer{
            overflow-x:auto;
            overflow-y:hidden;
            scroll-snap-type:x mandatory;
            scrollbar-width:none;
            padding:0 20px;
            width:100vw;
        }

        .card{
            height:340px;
            min-width:320px;
        }

        .container{
            margin:0;
        }

        #card3{
            display:none;
        }
    }

    .container{
        padding:30px 0;
    }

    .card{
        transition:.2s;
        cursor:pointer;
        background-size:cover;
        background-position:center;
    }

    .card h1{
        line-height:38px;
    }

    .status{
        padding:2px 8px;
    }

    #card1{
        background-image:linear-gradient(to bottom, rgba(0,0,0,0) 60%, rgba(0,0,0,1) 100%), url('../assets/img/mafia.png');
    }

    #card2{
        background-image:linear-gradient(to bottom, rgba(0,0,0,0) 60%, rgba(0,0,0,1) 100%), url('../assets/img/adventurous.png');
    }

    #card3{
        background-image:linear-gradient(to bottom, rgba(0,0,0,0) 50%, rgba(0,0,0,1) 100%), url('../assets/img/ready.png');
    }

    #card4{
        background-image:linear-gradient(to bottom, rgba(0,0,0,0) 40%, rgba(0,0,0,1) 100%), url('../assets/img/gift.png');
    }

    #card5{
        background-image:linear-gradient(to bottom, rgba(0,0,0,0) 60%, rgba(0,0,0,1) 100%), url('../assets/img/app.png');
    }
</style>