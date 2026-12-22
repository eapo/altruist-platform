<template>
  <div>
    <h2>{{getTitle}}</h2>
    <div class="row row-cols-1 row-cols-sm-2 row-cols-md-3 row-cols-lg-4 g-4">
      <div v-for="listing in listings" class="col">
        <div class="card h-100 listing">
          <img class="card-img-top" @click="goto(listing)" v-bind:src="listingImg(listing)" @error="useDefaultImg" alt="">
          <div class="card-body">
            <h5 class="card-title listing-title" :class="{ need: listing.isNeed }" v-html="listing.title" @click="goto(listing)">{{listing.title}}</h5>
            <h6 class="card-subtitle mb-2 text-muted">{{listing.category}}</h6>
            <p class="card-text" v-html="listing.description"></p>
            <p class="card-text"><small class="text-muted">{{listing.tags}}</small></p>
            <div v-if="isOwnedByMe(listing)">
              <a href="#" class="btn btn-primary" @click="setActive(listing)" data-bs-toggle="modal" data-bs-target="#listingModal">Edit</a>
              <a href="#" class="btn btn-danger" @click="deleteListing(listing)">Delete</a>
            </div>
            <div v-else>
              <a href="#" class="btn btn-primary" @click="takeListing(listing)">
                Inquiry
                <i class="fas fa-paper-plane"></i>
              </a>
            </div>
          </div>
          <div class="card-footer">
            <small class="">{{creatorOf(listing)}}</small>
            <small class="text-muted float-right">{{listing.createdAt.toLocaleDateString()}}</small>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { Session } from 'meteor/session';
import Listings from '/imports/api/collections/Listings'

export default {
  props: {
    isNeed: {
      type: String,
      default: "",
    },
    isServ: {
      type: String,
      default: "",
    },
    isGood: {
      type: String,
      default: "",
    },
    isOwn: {
      type: String,
      default: "",
    }
  },
  meteor: {
    $subscribe: {
      'listings': [],
    },
    listings () {
      let selector = {};
      if (this.isNeed !== "both" && this.isOwn !== "both") {
        const isNeed = this.isNeed === 'true' ? true : false
        const isServ = this.isServ === 'true' ? true : false
        const isGood = this.isGood === 'true' ? true : false
        const isOwn = this.isOwn === 'true' ? true : false
        selector = { isNeed }
        const userId = Meteor.userId()
        if (isServ) selector.category = 'services'
        if (isGood) selector.category = 'goods'
        if (isOwn) selector.createdBy = userId
        else selector.createdBy = { $ne: userId }
      }
      let listings = Listings.find(selector)
      if (Session.get("searchText")){
        const searchText = Session.get("searchText");
        listings = listings.fetch().filter(l =>
        l.title?.toLowerCase().search(searchText.toLowerCase()) >= 0
        || l.text?.toLowerCase().search(searchText.toLowerCase()) >= 0
        )
      }
      return listings;
    },
    getTitle() {
      const isNeed = this.isNeed === 'true' ? true : false
      const isServ = this.isServ === 'true' ? true : false
      const isGood = this.isGood === 'true' ? true : false
      const isOwn = this.isOwn === 'true' ? true : false
      let t = isOwn ? 'My ' : 'Browse '
      t += isNeed ? 'Needs' : (isGood ? 'Goods' : 'Services')
      return t;
    },
  },
  methods: {
    isOwnedByMe(listing) {
      return listing.createdBy === Meteor.userId();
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
    deleteListing(listing) {
      Meteor.call('removeListing', listing._id)
    },
    setActive(listing) {
      Session.set('listing', listing)
    },
    goto(listing) {
      this.$router.push({ name: 'View listing', params: { lid: listing._id } })
    },
    creatorOf(listing) {
      const userId = listing.createdBy
      const user = Meteor.users.findOne(userId)
      return user?.username
    },
    takeListing(listing) {
      const self = this;
      const deal = {
        listingId: listing._id,
      }
      Meteor.call('initiateDeal', deal, (err, res) => {
        self.$router.push({ name: 'View deal', params: { tid: res } })
      });
    }
  },
}
</script>

<style scoped>
</style>

