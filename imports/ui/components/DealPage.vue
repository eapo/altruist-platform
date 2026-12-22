<template>
    <div class="container">
        <div v-if="listing">
          <div class="row">
          <div class="col-md-3">
            <div class="card h-100">
                <img class="card-img-top" v-bind:src="listingImg(listing)" @error="useDefaultImg" alt="">
                <div class="card-body">
                    <h5 class="card-title" @click="goto(listing)" v-html="listing.title"></h5>
                    <h6 class="card-subtitle mb-2 text-muted">{{listing.category}}</h6>
                    <p class="card-text" v-html="listing.description"></p>
                    <p class="card-text"><small class="text-muted">{{listing.tags}}</small></p>
                </div>
            </div>
          </div>
          <div class="col-md-6">
            <Messenger></Messenger>
          </div>
          <div class="col-md-3">
            <div class="card h-100">
              <div class="card-body">
                <h5 class="card-title text-uppercase btn-outline-secondary">{{deal.status}}</h5>
                <h6 class="card-subtitle mb-2 text-muted">Listed by: {{getUserNameById(deal.listedBy)}}</h6>
                <h6 class="card-subtitle mb-2 text-muted">Taken by: {{getUserNameById(deal.takenBy)}}</h6>
                <ul class="list-group list-group-flush">
                    <li class="list-group-item">
                      <small v-html="dealStatusHints()"></small>
                    </li>
                    <li class="list-group-item">
                      <div v-if="deal.status === 'inquiry'">
                          <button class="btn btn-outline-warning" @click="changeStatus('canceled')">Cancel</button>
                          <button class="btn btn-success" @click="changeStatus('accepted')">Accept</button>
                      </div>
                      <div v-else-if="deal.status === 'accepted'">
                          <button class="btn btn-outline-warning" @click="changeStatus('disputed')">Dispute</button>
                          <button class="btn btn-success" data-bs-toggle="modal" data-bs-target="#reviewModal" @click="leaveReview()">Leave Review</button>
                      </div>
                    </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
        </div>
        <div v-else>Deal not found, or Session expired</div>
    </div>
</template>

<script>
import { Session } from 'meteor/session'
import Listings from '/imports/api/collections/Listings'
import Deals from '/imports/api/collections/Deals'
import Reviews from '/imports/api/collections/Reviews'
import Messenger from './Messenger.vue'

export default {
  data() {
    const dealId = this.$route.params.tid;
    return { 
      dealId
    };
  },
  components: {
    Messenger,
  },
  props: {
  },
  meteor: {
    $subscribe: {
      'listings': [],
      'dealsOfUser': [],
      'reviews': [],
    },
    deal() {
      const dealId = this.dealId;
      let deal = Deals.findOne(dealId);
      if (!deal) deal = {};
      Session.set('activeDeal', deal); // for Messenger
      return deal;
    },
    listing() {
      const dealId = this.dealId;
      let deal = Deals.findOne(dealId);
      let listing = deal?.listingId ? Listings.findOne(deal.listingId) : null;
      return listing;
    }
  },
  methods: {
    getUserNameById(userId) {
        const user = Meteor.users.findOne(userId)
        if (user) return user.username
        return 'Not found user'
    },
    dealStatusHints() {
        return this.deal?.getStatusObject(this.deal?.status).hint
    },
    goto(listing) {
      this.$router.push({ name: 'View listing', params: { lid: listing._id } })
    },
    changeStatus(status) {
        Meteor.call('statusChangeDeal', { dealId: this.dealId, status }, (err, res) => {
          if (err) {
            alert(err);
          }
        })
    },
    listingImg(listing) {
      const url = (listing && listing.imgURL || "").trim();
      return url || "/assets/images/altrueco-default.png";
    },
    useDefaultImg(event) {
      const fallback = "/assets/images/altrueco-default.png";
      if (event.target.getAttribute("src") === fallback) return;
      event.target.src = fallback;
    },
    leaveReview() {
      // TODO
    }
  },
}
</script>

<style scoped>
</style>
