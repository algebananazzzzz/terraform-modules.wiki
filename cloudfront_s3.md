<!-- BEGIN_TF_DOCS -->
## Resources

| Name | Type |
|------|------|
| [aws_cloudfront_distribution.s3_distribution](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudfront_distribution) | resource |
| [aws_cloudfront_origin_access_control.origin_access_control](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudfront_origin_access_control) | resource |
| [aws_s3_bucket.origin_bucket](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket) | resource |
| [aws_s3_bucket_policy.policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_policy) | resource |
| [aws_s3_bucket_versioning.versioning](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_versioning) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_origin_access_control_name"></a> [origin\_access\_control\_name](#input\_origin\_access\_control\_name) | n/a | `string` | n/a | yes |
| <a name="input_origin_bucket_name"></a> [origin\_bucket\_name](#input\_origin\_bucket\_name) | n/a | `string` | n/a | yes |
| <a name="input_cloudfront_aliases"></a> [cloudfront\_aliases](#input\_cloudfront\_aliases) | n/a | `list(string)` | `null` | no |
| <a name="input_cloudfront_custom_error_response"></a> [cloudfront\_custom\_error\_response](#input\_cloudfront\_custom\_error\_response) | n/a | <pre>list(object({<br>    error_code            = number<br>    response_code         = optional(number)<br>    error_caching_min_ttl = optional(number)<br>    response_page_path    = optional(string)<br>  }))</pre> | <pre>[<br>  {<br>    "error_code": 404,<br>    "response_code": 404,<br>    "response_page_path": "/404.html"<br>  }<br>]</pre> | no |
| <a name="input_cloudfront_default_cache_behaviour"></a> [cloudfront\_default\_cache\_behaviour](#input\_cloudfront\_default\_cache\_behaviour) | n/a | <pre>object({<br>    allowed_methods        = list(string)<br>    cached_methods         = list(string)<br>    compress               = bool<br>    default_ttl            = number<br>    min_ttl                = number<br>    max_ttl                = number<br>    viewer_protocol_policy = string<br>  })</pre> | <pre>{<br>  "allowed_methods": [<br>    "GET",<br>    "HEAD",<br>    "OPTIONS"<br>  ],<br>  "cached_methods": [<br>    "GET",<br>    "HEAD"<br>  ],<br>  "compress": true,<br>  "default_ttl": 3600,<br>  "max_ttl": 86400,<br>  "min_ttl": 0,<br>  "viewer_protocol_policy": "redirect-to-https"<br>}</pre> | no |
| <a name="input_cloudfront_default_root_object"></a> [cloudfront\_default\_root\_object](#input\_cloudfront\_default\_root\_object) | n/a | `string` | `"index.html"` | no |
| <a name="input_cloudfront_distribution_tags"></a> [cloudfront\_distribution\_tags](#input\_cloudfront\_distribution\_tags) | n/a | `map(string)` | `null` | no |
| <a name="input_cloudfront_geo_restriction"></a> [cloudfront\_geo\_restriction](#input\_cloudfront\_geo\_restriction) | n/a | <pre>object({<br>    locations        = list(string)<br>    restriction_type = string<br>  })</pre> | <pre>{<br>  "locations": [],<br>  "restriction_type": "none"<br>}</pre> | no |
| <a name="input_cloudfront_logging_configuration"></a> [cloudfront\_logging\_configuration](#input\_cloudfront\_logging\_configuration) | n/a | <pre>list(object({<br>    include_cookies = optional(bool)<br>    bucket_name     = string<br>    prefix          = optional(string)<br>  }))</pre> | `[]` | no |
| <a name="input_cloudfront_price_class"></a> [cloudfront\_price\_class](#input\_cloudfront\_price\_class) | n/a | `string` | `"PriceClass_200"` | no |
| <a name="input_cloudfront_viewer_certificate"></a> [cloudfront\_viewer\_certificate](#input\_cloudfront\_viewer\_certificate) | n/a | <pre>object({<br>    acm_certificate_arn      = string<br>    minimum_protocol_version = optional(string)<br>    ssl_support_method       = optional(string)<br>  })</pre> | `null` | no |
| <a name="input_origin_bucket_force_destroy"></a> [origin\_bucket\_force\_destroy](#input\_origin\_bucket\_force\_destroy) | n/a | `bool` | `false` | no |
| <a name="input_origin_bucket_tags"></a> [origin\_bucket\_tags](#input\_origin\_bucket\_tags) | n/a | `map(string)` | `null` | no |
| <a name="input_origin_bucket_versioning"></a> [origin\_bucket\_versioning](#input\_origin\_bucket\_versioning) | n/a | `string` | `"Disabled"` | no |
| <a name="input_s3_origin_id"></a> [s3\_origin\_id](#input\_s3\_origin\_id) | n/a | `string` | `"S3Origin"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_cloudfront_id"></a> [cloudfront\_id](#output\_cloudfront\_id) | n/a |
| <a name="output_distribution_domain_name"></a> [distribution\_domain\_name](#output\_distribution\_domain\_name) | n/a |
| <a name="output_distribution_hosted_zone_id"></a> [distribution\_hosted\_zone\_id](#output\_distribution\_hosted\_zone\_id) | n/a |
| <a name="output_distribution_origin"></a> [distribution\_origin](#output\_distribution\_origin) | n/a |
<!-- END_TF_DOCS -->