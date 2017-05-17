```html
<!--  Review Form -->
                        <form name="reviewForm" role="form">
                            <!--  Live Preview -->
                            <blockquote ng-show="review.stars">
                                <strong>{{review.stars}} Stars</strong>
                                {{review.body}}
                                <cite class="clearfix">—{{review.author}}</cite>
                            </blockquote>
                            <!--  Review Form -->
                            <h4>Submit a Review</h4>
                            <fieldset class="form-group">
                                <select ng-model="review.stars" class="form-control" ng-options="stars for stars in [5,4,3,2,1]" title="Stars">
                                    <option value="">Rate the Prototype</option>
                                </select>
                            </fieldset>
                            <fieldset class="form-group">
                                <textarea ng-model="review.body" class="form-control" placeholder="Write a short review of the application..." title="Review"></textarea>
                            </fieldset>
                            <fieldset class="form-group">
                                <input ng-model="review.author" type="email" class="form-control" placeholder="name@email.com" title="Email" />
                            </fieldset>
                            <fieldset class="form-group">
                                <input type="submit" class="btn btn-primary pull-right" value="Submit Review" />
                            </fieldset>
                        </form>