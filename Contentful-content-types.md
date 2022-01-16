# Contentful content types
These need to be implemented in Contentful to serve content to the site. More about this can be found [here](https://www.contentful.com/developers/docs/concepts/data-model/).

There are three types:

* [Project](#Project)
* [Blog Post](#Blogpost)
* [Author](#Author)

Use the json schemas below to import each content type into Contentful.

## Project
```json
{
  "name": "Project",
  "description": "Case study for a project of mine",
  "displayField": "title",
  "fields": [
    {
      "id": "title",
      "name": "title",
      "type": "Symbol",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "slug",
      "name": "slug",
      "type": "Symbol",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "heroImage",
      "name": "hero image",
      "type": "Link",
      "localized": false,
      "required": false,
      "validations": [],
      "disabled": false,
      "omitted": false,
      "linkType": "Asset"
    },
    {
      "id": "shortDescription",
      "name": "short description",
      "type": "Symbol",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "description",
      "name": "description",
      "type": "Text",
      "localized": false,
      "required": false,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "year",
      "name": "year",
      "type": "Integer",
      "localized": false,
      "required": false,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "linkLive",
      "name": "link live",
      "type": "Symbol",
      "localized": false,
      "required": false,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "linkGithub",
      "name": "link github",
      "type": "Symbol",
      "localized": false,
      "required": false,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "role",
      "name": "role",
      "type": "Symbol",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "client",
      "name": "client",
      "type": "Symbol",
      "localized": false,
      "required": false,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "body",
      "name": "body",
      "type": "Text",
      "localized": false,
      "required": false,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "sorting",
      "name": "sorting",
      "type": "Integer",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    }
  ],
  "sys": {
    "space": {
      "sys": {
        "type": "Link",
        "linkType": "Space",
        "id": "i5kwj2n2u0ae"
      }
    },
    "id": "project",
    "type": "ContentType",
    "createdAt": "2021-12-13T14:03:01.344Z",
    "updatedAt": "2022-01-16T11:24:17.657Z",
    "environment": {
      "sys": {
        "id": "master",
        "type": "Link",
        "linkType": "Environment"
      }
    },
    "publishedVersion": 15,
    "publishedAt": "2022-01-16T11:24:17.657Z",
    "firstPublishedAt": "2021-12-13T14:03:01.821Z",
    "createdBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1HDhkQlO8vJp8yhn4sdgjI"
      }
    },
    "updatedBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1HDhkQlO8vJp8yhn4sdgjI"
      }
    },
    "publishedCounter": 8,
    "version": 16,
    "publishedBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1HDhkQlO8vJp8yhn4sdgjI"
      }
    }
  }
}
```

## Blogpost
```json
{
  "name": "Blog Post",
  "description": "A blog post for my personal blog",
  "displayField": "title",
  "fields": [
    {
      "id": "title",
      "name": "Title",
      "type": "Symbol",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "slug",
      "name": "Slug",
      "type": "Symbol",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "description",
      "name": "Description",
      "type": "Text",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "publishDate",
      "name": "Publish Date",
      "type": "Date",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "body",
      "name": "Body",
      "type": "Text",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "author",
      "name": "Author",
      "type": "Link",
      "localized": false,
      "required": true,
      "validations": [
        {
          "linkContentType": [
            "author"
          ]
        }
      ],
      "disabled": false,
      "omitted": false,
      "linkType": "Entry"
    }
  ],
  "sys": {
    "space": {
      "sys": {
        "type": "Link",
        "linkType": "Space",
        "id": "i5kwj2n2u0ae"
      }
    },
    "id": "blogPost",
    "type": "ContentType",
    "createdAt": "2021-12-02T12:46:40.594Z",
    "updatedAt": "2021-12-10T10:38:38.702Z",
    "environment": {
      "sys": {
        "id": "master",
        "type": "Link",
        "linkType": "Environment"
      }
    },
    "publishedVersion": 39,
    "publishedAt": "2021-12-10T10:38:38.702Z",
    "firstPublishedAt": "2021-12-02T12:46:41.087Z",
    "createdBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1HDhkQlO8vJp8yhn4sdgjI"
      }
    },
    "updatedBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1HDhkQlO8vJp8yhn4sdgjI"
      }
    },
    "publishedCounter": 20,
    "version": 40,
    "publishedBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1HDhkQlO8vJp8yhn4sdgjI"
      }
    }
  }
}
```

## Author
```json
{
  "name": "Author",
  "description": "The author of a blog post",
  "displayField": "name",
  "fields": [
    {
      "id": "name",
      "name": "Name",
      "type": "Symbol",
      "localized": false,
      "required": false,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "link",
      "name": "Link",
      "type": "Symbol",
      "localized": false,
      "required": false,
      "validations": [],
      "disabled": false,
      "omitted": false
    }
  ],
  "sys": {
    "space": {
      "sys": {
        "type": "Link",
        "linkType": "Space",
        "id": "i5kwj2n2u0ae"
      }
    },
    "id": "author",
    "type": "ContentType",
    "createdAt": "2021-12-10T10:37:51.813Z",
    "updatedAt": "2021-12-10T10:37:52.444Z",
    "environment": {
      "sys": {
        "id": "master",
        "type": "Link",
        "linkType": "Environment"
      }
    },
    "publishedVersion": 1,
    "publishedAt": "2021-12-10T10:37:52.444Z",
    "firstPublishedAt": "2021-12-10T10:37:52.444Z",
    "createdBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1HDhkQlO8vJp8yhn4sdgjI"
      }
    },
    "updatedBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1HDhkQlO8vJp8yhn4sdgjI"
      }
    },
    "publishedCounter": 1,
    "version": 2,
    "publishedBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1HDhkQlO8vJp8yhn4sdgjI"
      }
    }
  }
}
```

