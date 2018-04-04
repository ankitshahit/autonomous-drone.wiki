1.We should keep <script> tag including the angular.js and related angular scripts at the bottom of the page to improve the app load time. This is because the HTML loading would then not be blocked by loading of angular.js and related scripts.

2.one should avoid creating controllers in the global scope. Rather, one should use “.controller” method of the Angular Module to work with $scope object.
Eg : var TestApp = angular.module('TestApp', []);
TestApp.controller('treReport_Controller',function($scope,$rootScope,$http,$filter)

3.A controller should contain only the business logic needed for a single view. The functionality should rather be moved to services and these services should be injected into the controllers using dependency injection.

4.User error function for every API call to show user valid error if any occurred.

