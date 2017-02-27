## Following dependencies are required
```XML
<!-- For Image Upload -->
		<dependency>
			<groupId>commons-fileupload</groupId>
			<artifactId>commons-fileupload</artifactId>
			<version>1.3.2</version>
		</dependency>
		<dependency>
			<groupId>commons-io</groupId>
			<artifactId>commons-io</artifactId>
			<version>2.5</version>
		</dependency>

```
## Creating a Respone model for sending the message on successful or on failure of image
```JAVA
package com.niit.mks.model;

public class Response {

	private int code;

	private String message;

	public Response() {
	}

	public Response(int code, String message) {
		super();
		this.code = code;
		this.message = message;
	}

	public int getCode() {
		return code;
	}

	public void setCode(int code) {
		this.code = code;
	}

	public String getMessage() {
		return message;
	}

	public void setMessage(String message) {
		this.message = message;
	}

}


```
## Creating a UploadController
```Java
package com.niit.mks.controller;

import java.io.File;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.PropertySource;
import org.springframework.context.support.PropertySourcesPlaceholderConfigurer;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;

import com.niit.mks.dao.UserDAO;
import com.niit.mks.model.Response;

@RestController
@PropertySource("classpath:config.properties")
public class UploadController {
	
	
	@Autowired
	private UserDAO userDAO;

	// this is an absolute path
	@Value("${imageBasePath}")
	private String imageBasePath;

	@PostMapping("/uploadPicture")
	public ResponseEntity<Response> uploadProfilePicture(@RequestParam("file") MultipartFile file,
			@RequestParam("id") int id) {

		String message = null;

		// We would be using the USER_PROFILE as a prefix so that we can use
		// other prefix
		String fileName = "USER_" + id + ".png";

		if (uploadFile(imageBasePath, fileName, file)) {

			// update the picture id in the database table by using userDAO
			userDAO.updateUserProfileId(fileName, id);

			// in the response the filename of the new image will be send
			return new ResponseEntity<Response>(new Response(1, fileName), HttpStatus.OK);
		} else {
			message = "Failed to update the profile picture!";
			return new ResponseEntity<Response>(new Response(0, message), HttpStatus.NOT_FOUND);
		}

	}

	private boolean uploadFile(String directory, String fileName, MultipartFile file) {

		// Create the directory if does not exists
		if (!new File(directory).exists()) {
			new File(directory).mkdirs();
		}

		try {
			file.transferTo(new File(directory + fileName));
			return true;
		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return false;

	}
	
	//To resolve ${} in @Value
    @Bean
    public static PropertySourcesPlaceholderConfigurer propertyConfigInDev() {
        return new PropertySourcesPlaceholderConfigurer();
    }  

}
```
## For dynamically adding the image, create a config.properties file in the resource directory
```XML
imageBasePath = E:/NIIT/Project/online_collaboration/assets/img/
```
## Add the below code in the ApplicationIntializer
```JAVA
@Override
	protected void customizeRegistration(Dynamic registration) {
		 // upload temp file will put here
        File uploadDirectory = new File(System.getProperty("java.io.tmpdir"));

        // register a MultipartConfigElement
        MultipartConfigElement multipartConfigElement =
                new MultipartConfigElement(uploadDirectory.getAbsolutePath(),
                        maxUploadSizeInMb, maxUploadSizeInMb * 2, maxUploadSizeInMb / 2);
				
		registration.setInitParameter("dispatchOptionsRequest", "true");
		registration.setAsyncSupported(true);
		registration.setMultipartConfig(multipartConfigElement);
		super.customizeRegistration(registration);
	}

```
## Create a Bean in the ApplicationConfiguration class
```JAVA
@Bean
    public MultipartResolver multipartResolver() {
        return new CommonsMultipartResolver();
    }

```
## Create a module in the front end
```ANGULARJS
var UploadModule = angular.module('UploadModule', []);

UploadModule.directive('fileModel', ['$parse', function ($parse) {
    return {
        restrict: 'A',
        link: function (scope, element, attrs) {
            var model = $parse(attrs.fileModel);
            console.log(model);
            var modelSetter = model.assign;
            element.bind('change', function () {
                scope.$apply(function () {
                    modelSetter(scope, element[0].files[0]);
                });
            });
        }
    };
}]);
```
## Create a Service for Uploading


```AngularJS
// factory that contains the file upload function
UploadModule.factory('UploadFactory', ['$q', '$http', '$rootScope', function ($q, $http, $rootScope) {

    var url = 'http://localhost:9090/Phoenix/';

    return {
        uploadFile: uploadFile,
    };
    // uploadFile function to upload the image on the server
    function uploadFile(file) {

        var deferred = $q.defer();

        // NOTE: the 'Content-Type' is undefined to add a boundary between the multipart content
        // and other data content which is added automatically thats why here we don't use 

        var fd = new FormData();
        fd.append('file', file);
        // send the user id which can be used to update the usera
        // and to set the file name
        fd.append('id', $rootScope.user.userId);
        console.log(fd);
        $http.post(url + '/uploadPicture', fd, {
            transformRequest: angular.identity,
            headers: { 'Content-Type': undefined }
        })
            .then(
            function (response) {
                deferred.resolve(response.data);
            },
            function (error) {
                console.log(error);
                deferred.reject(error);
            }
            );
        return deferred.promise;
    }
}]);
```
## Now create a Controller
```AngularJS
UploadModule.controller('UploadController', ['UploadFactory', 'AuthenticationFactory', '$rootScope', '$scope', '$timeout', function (UploadFactory, AuthenticationService, $rootScope, $scope, $timeout) {
    var self = this;
    self.picture = undefined;

    self.customer = AuthenticationFactory.loadUserFromCookie();

    // the decached technique is used to see the updated image immediately with out page refresh
    self.customer.pictureId = self.customer.pictureId + '?decached=' + Math.random();

    // once the controller loads call the jQuery
    $timeout(function () {
        load();
    }, 100);

    // to upload the file    
    self.uploadFile = function () {

        if (self.picture == undefined) {
            return;
        }
        // self.picture will get the value from the directive created previously
        // it is bind to the HTML input  
        UploadService.uploadFile(self.picture)
            .then(
            function (response) {
                $rootScope.message = 'Profile picture updated successfully!';
                //message contains the pictureId updated in the backend too
                self.customer.pictureId = response.message + '?decached=' + Math.random();
                // update the controller user too
                $rootScope.user.pictureId = response.message + '?decached=' + Math.random();
                // need to update the cookie value too
                AuthenticationFactory.saveUser($rootScope.user);

                // hide the card panel by setting the rootScope.message as undefined
                $timeout(function () {
                    $rootScope.message = undefined;
                }, 2000);

            },
            function (error) {
                console.log(error);
            }
            )
    };
}]);


```
