<template>
  <div class="container">
    <div class="fixed-bottom bg-warning p-2 bd-highlight">
      <div class="container-fluid">
        This is your private view. <a class="" href="#">See what others see</a>
      </div>
    </div>
    <div class="card mb-4 border-0">
      <div class="row g-0">
        <div class="col-5 col-sm-3 text-center">
          <a href="#" @click="photoUpload"><img class="avatar rounded-circle img-thumbnail" :alt="currentUser.realname" v-bind:src="avatarimg" /></a>
        </div>
        <div class="col-7 col-sm-8 profile">
          <div class="card-body">
            <h2 class="card-title">{{currentUser.nickname}} <sup class="ascore">💝 369</sup></h2>
            <h6 class="card-title">@{{currentUser.username}}</h6>
            <p class="card-text" v-html="currentUser.bio"></p>
          </div>
        </div>
        <div class="card-footer text-right border-0 bg-transparent">
          <small class="text-muted">
            <a href="#" class="btn btn-sm btn-outline-secondary" @click="photoUpload">Change photo</a>
            <a href="#" class="btn btn-sm btn-outline-secondary" @click="activate(currentUser)" data-bs-toggle="modal" data-bs-target="#profileModal">Edit profile</a>
          </small>
        </div>
      </div>
    </div>

    <div class="accordion" id="accordionPanelsStayOpenExample">
      <div class="accordion-item">
        <h2 class="accordion-header" id="panelsStayOpen-headingOne">
          <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#panelsStayOpen-collapseOne" aria-expanded="true" aria-controls="panelsStayOpen-collapseOne">
            Relations
          </button>
        </h2>
        <div id="panelsStayOpen-collapseOne" class="accordion-collapse collapse show" aria-labelledby="panelsStayOpen-headingOne">
          <div class="accordion-body">
            <div v-for="relation in relations" class="col">
              <div class="card h-100">
                <img class="card-img-top rounded-circle" src="/assets/images/altrueco-default.png" alt="Card image cap">
                <div class="card-body">
                  <h5 class="card-title">{{relation.name}}</h5>name
                  <h6 class="card-subtitle mb-2 text-muted">zone number: {{relation.zonenumber}}</h6>
                  <h6 class="card-subtitle mb-2 text-muted">deal counter: </h6>
                  <p class="card-text">{{relation.description}}</p>
                </div>
                <div class="card-footer">
                  <small class="text-muted">{{relation.createdAt.toLocaleDateString()}}</small>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div class="accordion-item">
        <h2 class="accordion-header" id="panelsStayOpen-headingTwo">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#panelsStayOpen-collapseTwo" aria-expanded="false" aria-controls="panelsStayOpen-collapseTwo">
            Deals
          </button>
        </h2>
        <div id="panelsStayOpen-collapseTwo" class="accordion-collapse collapse" aria-labelledby="panelsStayOpen-headingTwo">
          <div class="accordion-body">
            <div class="col" >
              <div class="card h-100">
                <ol class="list-group list-group-numbered" >
                  <li v-for="deal in deals" class="list-group-item d-flex justify-content-between align-items-start">
                    <div class="ms-2 me-auto">
                      <div class="fw-bold">{{getTitle(deal.listingId)}}</div>
                        <span>date: {{deal.createdAt.toLocaleDateString()}}</span>
                        <span>status: {{deal.status}}</span>
                    </div>
                    <span class="badge bg-primary rounded-pill">14</span>
                  </li>
                </ol>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div class="accordion-item">
        <h2 class="accordion-header" id="panelsStayOpen-headingThree">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#panelsStayOpen-collapseThree" aria-expanded="false" aria-controls="panelsStayOpen-collapseThree">
            Active Listings
          </button>
        </h2>
        <div id="panelsStayOpen-collapseThree" class="accordion-collapse collapse" aria-labelledby="panelsStayOpen-headingThree">
          <div class="accordion-body">
            <p><strong>All the active listings will show up here</strong></p>
            <div class="col" >
              <div class="card h-100">
                <ol class="list-group list-group-numbered" >
                  <li v-for="listing in listings" class="list-group-item d-flex justify-content-between align-items-start">
                    <div class="ms-2 me-auto">
                      <div class="fw-bold">{{getTitle(listing._id)}}</div>
                        <span>date: {{listing.createdAt.toLocaleDateString()}}</span>
                        <span>{{listing.category}}</span>
                        <span v-if="listing.isNeed"> need</span>
                    </div>
                    <span class="badge bg-primary rounded-pill">14</span>
                  </li>
                </ol>
              </div>
            </div>
            <a href="#" class="btn btn-success" data-bs-toggle="modal" data-bs-target="#listingModal">List your Resources and Needs!</a>
          </div>
        </div>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<script>
import { Photos } from '/imports/api/collections/Photos';
import Deals from '/imports/api/collections/Deals.js';
import Listings from '/imports/api/collections/Listings'

export default {
  name: "Profile",
  data() {
    return {
    }
  },
  components: {
  },
  meteor: {
    currentUser () {
      return Meteor.user();
    },
    avatarimg() {
      return Meteor.user()?.avatar;
    },
    $subscribe: {
      'users': [],
    },
    relations () {
    },
    deals () {
      userId = Meteor.userId();
       const deals = Deals.find({
        $or: [
          { listedBy: userId },
          { takenBy: userId },
        ],
      });
      console.log(deals.fetch());
      return deals;
    },
    listings () {
      userId = Meteor.userId();
      const lst = Listings.find({ createdBy: userId });
      console.log(lst.fetch());
      return lst;
    },
  },
  methods: {
    photoUpload () {
      Photos.upload(
        { category: 'userAvatar' },
        function oncomplete(file) {
          Meteor.call('updateAvatar', file.path, (error) => {
            if (error) {
              alert(error.error)
            } else {
            console.log("update success");
            }
          })
      });
    },
    activate(user) {
      Session.set('profile', user);
    },
    getTitle (id) {
      return Listings.findOne(id).title;
    }
  }
}
</script>

<style scoped>
  .text-right {
    text-align: right !important;
  }
  img.avatar.img-thumbnail {
    max-height: 16rem;
  }
</style>
