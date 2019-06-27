FORMAT: 1A
HOST: https://molxperiment.pythonanywhere.com/

# Resource


# molxperience

Molxperience is a simple API allowing jobseekers to add CV:s search jobs per CV keywords and save jobs applied. Documentation will be at [Apiary](http://docs.molxperience.apiary.io).

# molxperience Root [/]

This resource does not have any attributes. It will offer root link in the JSON body.
(TBD: later on there shall be employers and educators section. Then the api will be changed so that entrypoint is changed to having three links respecting to the user groups of the api)

It is recommend to follow the “url” link values, [Link](https://tools.ietf.org/html/rfc5988) or Location headers where applicable to retrieve resources. Instead of constructing your own URLs, to keep your client decoupled from implementation details.

## Retrieve the Entry Point [GET]

+ Response 200 (application/json)

    {
        "RegisterUsers": "/{user}"
        "@namespaces": {
            "jobmol": {
                "name": "http://wherever.this.server.is/jobsmeta/link-relations/#"
            }
    }

## Job seeker 
Resources related to job seeking activities in the api. That currently being the only activity group 

## RegisterUsers [/api/{user}]
User who uses the system, data filtered hy item. user must know his user ID. 
A user object has the following attributes:
+ username string
+ userid, generated, used in url
+ password, optional

+ Parameters 
    + user: (required, number) - user identifier number shown at uri to separate from other users. [TBD: add JWT token handling, so that uri manipulation will not work]
### get user [GET]
+ Response 200 (application/json)
~~~ 
    {
        username: {username}
        "@controls": {
            "jobmol:signin": {
                "href": "/api/{user}/cvlist"
                "method: "POST"
            },
            "schema": {
                "type": "object",
                "properties": {
                    "password": {
                        "description": "password for sigining in",
                        "type": "string"
                    }
                },
                "required": ["password"]
            }
        } 
    }
~~~ 

+ Response 404 Not Found

### signin [POST]
As parameter json password for username is given. (look above). In succefull case we are leaving this resource and arriving to MyCvs-resource. 
/api/{user}/cvlist
+ Response 200 (application/json)
~~~ 
    {
        username: {username}
        "@controls": {
            "jobmol:sign_in": {
                "href": "/api/{user}/cvlist",
                "method": "POST"
            },
            "schema": {
                "type": "object",
                "properties": {
                    "password": {
                        "description": "password for sigining in",
                        "type": "string"
                    }
                },
                "required": ["password"]
    }
~~~ 

+ response 403 Forbidden
Sign in failed, will return nothing in body. 

## MyCvs [/api/{user}/cvlist]
List of CV:s user has composed to apply jobs. coming from registeruser. 
A MyCvs is a list having kewordlists in. list items have following attributes:
+ CV descriptions string
+ array of keywords

+ Parameters 
    + user: (required, number) - user identifier number shown at uri to separate from other users. [TBD: add JWT token handling, so that uri manipulation will not work]

+ Response 200 (application/json)
~~~ 
    {
        users_cv_list: {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
        "@controls": {
            "jobmol:signout": {
                "href": "/api/{user}",
                "method": "GET"
            },
            "jobmol:cv-item": {
                "href": "/api/{user}/cvlist/{cv}",
                "method": "GET"
            },   
            "jobmol:add-CV": {
                "href": "/api/{user}/cvlist",
                "method": "POST"
            },
            "schema": {
                "type": "object",
                "properties": {
                    "cv_descr": {
                        "description": "cv description",
                        "type": "string"
                    },
                    "keywordlist": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    }

                },
                "required": ["cv_descr", "keywordlist"]
    }
~~~ 
## CVItem [/api/{user}/cvlist/{cv}]
a CV of a user, having keywords assigned to it
+ Response 200 (application/json)
~~~ 
    {
        "cv_descr": {
            "description": "cv description",
            "type": "string"
        },
        "keywordlist": {
            "type": "array",
            "items": {
                "type": "string"
            }
        },
        "@controls": {
            "edit": {
                "href": "/api/{user}/cvlist/{cv}",
                "method": "PUT"
            },
            "delete": {
                "href": "/api/{user}/cvlist/{cv}",
                "method": "DELETE"
            },
            "jobmol:browse-keyword": {
                "href": "/api/{user}/cvlist/{cv}/allkeywords",
                "method": "GET"
            },
            "jobmol:browse-matching": {
                "href": "/api/{user}/cvlist/{cv}/matchingjobs",
                "method": "GET"
            },
            "jobmol:my-cv-list": {
                "href": "/api/{user}/cvlist",
                "method": "GET"
            },
            "schema": {
                "type": "object",
                "properties": {
                    "cv_descr": {
                        "description": "cv description",
                        "type": "string"
                    },
                    "keywordlist": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    }
                },
                "required": ["cv_descr", "keywordlist"]
            }
        }
    }
~~~ 

## MatchingJobs [/api/{user}/cvlist/{cv}/matchingjobs]
Jobs that mactch the CV user has selected for detailed handling
+ Response 200 (application/json)

## AppliedJobs [/api/{user}/cvlist/{cv}/appliedjobs] 
Jobs that have been applied with the CV user has selected
+ Response 200 (application/json)
## KeyWordCollection [/api/{user}/cvlist/{cv}/allkeywords]
the collection of all keywords available to user, possibly filtered with technical area
## KeywordItem [/api/{user}/cvlist/{cv}/allkeywords/{keyword}]
A sigle meaningful keyword used in CV:s and job adverts 



## Question [/questions/{question_id}]
has the following attributes:
+ 

### View a Questions Detail [GET]

+ Response 200 (application/json)

