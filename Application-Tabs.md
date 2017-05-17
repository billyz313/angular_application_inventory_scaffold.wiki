`<!-- Application Tabs  -->
                <section>
                    <ul class="nav nav-pills">
                        <li> <a href ng-click="tab = 1">Description</a> </li>
                        <li> <a href ng-click="tab = 2">Specifications</a> </li>
                        <li> <a href ng-click="tab = 3">Reviews</a> </li>
                    </ul>
                    <div class="panel" ng-show="tab === 1">
                        <h4>Description</h4>
                        <blockquote>{{application.description}}</blockquote>
                    </div>
                    <div class="panel" ng-show="tab === 2">
                        <h4>Specs</h4>
                        <ul class="list-unstyled">
                            <li>
                                <strong>Environment</strong> : {{application.environment}}
                            </li>
                            <li>
                                <strong>Language</strong> : {{application.language}}
                            </li>
                            <li>
                                <strong>Status</strong> : {{application.status}}
                            </li>
                        </ul>
                    </div>
                    <div class="panel" ng-show="tab === 3">
                        <h4>Reviews</h4>
                        <blockquote>None yet</blockquote>
                    </div>
            </section>`