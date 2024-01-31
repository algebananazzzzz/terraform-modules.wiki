<!-- BEGIN_TF_DOCS -->
## Resources

| Name | Type |
|------|------|
| [aws_cloudwatch_log_group.logs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_lambda_alias.aliases](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_alias) | resource |
| [aws_lambda_function.lambda](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function) | resource |
| [aws_s3_object.s3_deployment](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_object) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_deployment_package"></a> [deployment\_package](#input\_deployment\_package) | Configuration for the deployment package. Accepts an object with `local_path` specified | <pre>object({<br>    local_path        = optional(string)<br>    s3_bucket         = optional(string)<br>    s3_key            = optional(string)<br>    s3_object_version = optional(string)<br>    s3_create_object_from_local = optional(object({<br>      local_path = string<br>    }))<br>  })</pre> | n/a | yes |
| <a name="input_execution_role_name"></a> [execution\_role\_name](#input\_execution\_role\_name) | Friendly name for the IAM execution role the lambda function will assume. | `string` | n/a | yes |
| <a name="input_function_name"></a> [function\_name](#input\_function\_name) | Unique name for your Lambda Function | `string` | n/a | yes |
| <a name="input_aliases"></a> [aliases](#input\_aliases) | Configuration for aliases to be created for the function. Takes a map of object specifying `alias_name` and `description` (optional). | <pre>map(object({<br>    alias_name  = string<br>    description = optional(string)<br>  }))</pre> | `{}` | no |
| <a name="input_architectures"></a> [architectures](#input\_architectures) | Instruction set architecture for your Lambda function. Valid values are [x86\_64] and [arm64] | `list(string)` | `null` | no |
| <a name="input_description"></a> [description](#input\_description) | Description of what your Lambda Function does. | `string` | `null` | no |
| <a name="input_environment_variables"></a> [environment\_variables](#input\_environment\_variables) | Map of environment variables that are accessible from the function code during execution | `map(string)` | `null` | no |
| <a name="input_ephemeral_storage_size"></a> [ephemeral\_storage\_size](#input\_ephemeral\_storage\_size) | The size of the Lambda function Ephemeral storage (/tmp) represented in MB. | `number` | `512` | no |
| <a name="input_execution_role_policy_document"></a> [execution\_role\_policy\_document](#input\_execution\_role\_policy\_document) | Configuration for a custom policiy to be associated with the execution role. Takes `name`, `description`, `version` and `statements`. | <pre>object({<br>    name        = optional(string)<br>    description = optional(string)<br>    version     = optional(string)<br>    statements = map(object({<br>      effect    = string<br>      actions   = list(string)<br>      resources = optional(list(string))<br>      conditions = optional(map(object({<br>        context_variable = string<br>        values           = list(string)<br>      })))<br>    }))<br>    tags = optional(map(string))<br>  })</pre> | `null` | no |
| <a name="input_handler"></a> [handler](#input\_handler) | Function entrypoint in your code | `string` | `null` | no |
| <a name="input_layers"></a> [layers](#input\_layers) | List of Lambda Layer Version ARNs (maximum of 5) to attach to your Lambda Function | `list(string)` | `null` | no |
| <a name="input_logs_retention_in_days"></a> [logs\_retention\_in\_days](#input\_logs\_retention\_in\_days) | Number of days you want to retain log events in the Lambda log group. | `number` | `30` | no |
| <a name="input_memory_size"></a> [memory\_size](#input\_memory\_size) | Amount of memory in MB your Lambda Function can use at runtime. | `number` | `128` | no |
| <a name="input_reserved_concurrent_executions"></a> [reserved\_concurrent\_executions](#input\_reserved\_concurrent\_executions) | Amount of reserved concurrent executions for this lambda function. A value of 0 disables lambda from being triggered and -1 removes any concurrency limitations | `number` | `-1` | no |
| <a name="input_runtime"></a> [runtime](#input\_runtime) | Identifier of the function's runtime | `string` | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Map of tags to assign to the Lambda function. | `map(string)` | `null` | no |
| <a name="input_timeout"></a> [timeout](#input\_timeout) | Amount of time your Lambda Function has to run in seconds. | `number` | `3` | no |
| <a name="input_vpc_config"></a> [vpc\_config](#input\_vpc\_config) | VPC Configuration for the Lambda function. Takes `subnet_ids`, `security_group_ids` and `ipv6_allowed_for_dual_stack` | <pre>object({<br>    subnet_ids                  = list(string)<br>    security_group_ids          = list(string)<br>    ipv6_allowed_for_dual_stack = optional(bool)<br>  })</pre> | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_aliases_arn"></a> [aliases\_arn](#output\_aliases\_arn) | n/a |
| <a name="output_aliases_invoke_arn"></a> [aliases\_invoke\_arn](#output\_aliases\_invoke\_arn) | n/a |
| <a name="output_aliases_name"></a> [aliases\_name](#output\_aliases\_name) | n/a |
| <a name="output_aliases_version"></a> [aliases\_version](#output\_aliases\_version) | n/a |
| <a name="output_execution_role_arn"></a> [execution\_role\_arn](#output\_execution\_role\_arn) | n/a |
| <a name="output_execution_role_name"></a> [execution\_role\_name](#output\_execution\_role\_name) | n/a |
| <a name="output_function_arn"></a> [function\_arn](#output\_function\_arn) | n/a |
| <a name="output_function_invoke_arn"></a> [function\_invoke\_arn](#output\_function\_invoke\_arn) | n/a |
| <a name="output_function_name"></a> [function\_name](#output\_function\_name) | n/a |
| <a name="output_function_version"></a> [function\_version](#output\_function\_version) | n/a |
<!-- END_TF_DOCS -->