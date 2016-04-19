**Controllers**

**Controllers asynchronously handle the HTTP requests and give a response to the client.**

They can deal with four HTTP methods, GET, POST, PUT and DELETE, each one will be canalized into its respective function: handle_get(http_request), handle_post(http_request), handle_put( http_request) and handle_delete(http_request).

All controllers inherit from a Controller abstract class.

Example of controller:

    #include "granada/http/controller/controller.h"
    
    namespace granada{
      namespace http{
        namespace controller{
          class ExampleController : public Controller {
            public:

              /**
                * Constructor
                */
                ExampleController(utility::string_t url);

            private:

	          /**
	           * Handles HTTP GET requests.
	           * @param request HTTP request.
	           */
	          void handle_get(http_request request);
	
	
	          /**
	           * Handles HTTP PUT requests.
	           * @param request HTTP request.
	           */
	          void handle_put(http_request request);
	
	
	          /**
	           * Handles HTTP POST requests.
	           * @param request HTTP request.
	           */
	          void handle_post(http_request request);
	
	
	          /**
	           * Handles HTTP DELETE requests.
	           * @param request HTTP request.
	           */
	          void handle_delete(http_request request);
	      };
	    }
	  }
	}

Implementation of post requests handle function:

    void ExampleController::handle_post(web::http::http_request request)
    {
      web::http::http_response response;
      // (...)
      request.reply(response);
    }
