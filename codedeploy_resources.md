<!-- BEGIN_TF_DOCS -->
## Resources

| Name | Type |
|------|------|
| [aws_codedeploy_app.deploy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codedeploy_app) | resource |
| [aws_codedeploy_deployment_config.deployment_config](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codedeploy_deployment_config) | resource |
| [aws_codedeploy_deployment_group.deploy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codedeploy_deployment_group) | resource |
| [aws_iam_role.codedeploy_service_role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_codedeploy_app_name"></a> [codedeploy\_app\_name](#input\_codedeploy\_app\_name) | n/a | `string` | n/a | yes |
| <a name="input_codedeploy_deployment_config_name"></a> [codedeploy\_deployment\_config\_name](#input\_codedeploy\_deployment\_config\_name) | n/a | `string` | n/a | yes |
| <a name="input_codedeploy_deployment_group_name"></a> [codedeploy\_deployment\_group\_name](#input\_codedeploy\_deployment\_group\_name) | n/a | `string` | n/a | yes |
| <a name="input_codedeploy_service_role_name"></a> [codedeploy\_service\_role\_name](#input\_codedeploy\_service\_role\_name) | n/a | `string` | n/a | yes |
| <a name="input_compute_platform"></a> [compute\_platform](#input\_compute\_platform) | n/a | `string` | n/a | yes |
| <a name="input_deployment_style"></a> [deployment\_style](#input\_deployment\_style) | n/a | <pre>object({<br>    deployment_option = string<br>    deployment_type   = string<br>  })</pre> | n/a | yes |
| <a name="input_auto_rollback_configuration"></a> [auto\_rollback\_configuration](#input\_auto\_rollback\_configuration) | n/a | <pre>object({<br>    enabled = bool<br>    events  = list(string)<br>  })</pre> | `null` | no |
| <a name="input_blue_green_deployment_config"></a> [blue\_green\_deployment\_config](#input\_blue\_green\_deployment\_config) | n/a | <pre>object({<br>    deployment_ready_option = object({<br>      action_on_timeout    = string<br>      wait_time_in_minutes = optional(number)<br>    })<br>    terminate_blue_instances_on_deployment_success = object({<br>      action                           = string<br>      termination_wait_time_in_minutes = optional(number)<br>    })<br>  })</pre> | `null` | no |
| <a name="input_create_codedeploy_app"></a> [create\_codedeploy\_app](#input\_create\_codedeploy\_app) | n/a | `bool` | `false` | no |
| <a name="input_create_codedeploy_deployment_config"></a> [create\_codedeploy\_deployment\_config](#input\_create\_codedeploy\_deployment\_config) | n/a | <pre>object({<br>    type = string<br>    time_based_linear = optional(object({<br>      interval   = number<br>      percentage = number<br>    }))<br>    time_based_canary = optional(object({<br>      interval   = number<br>      percentage = number<br>    }))<br>  })</pre> | `null` | no |
| <a name="input_create_codedeploy_service_role"></a> [create\_codedeploy\_service\_role](#input\_create\_codedeploy\_service\_role) | n/a | `bool` | `false` | no |
| <a name="input_ecs_load_balancer_info"></a> [ecs\_load\_balancer\_info](#input\_ecs\_load\_balancer\_info) | n/a | <pre>object({<br>    prod_traffic_route_listener_arns = list(string)<br>    test_traffic_route_listener_arns = optional(list(string))<br>    target_group_1_name              = string<br>    target_group_2_name              = string<br>  })</pre> | `null` | no |
| <a name="input_ecs_service"></a> [ecs\_service](#input\_ecs\_service) | n/a | <pre>object({<br>    cluster_name = string<br>    service_name = string<br>  })</pre> | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_codedeploy_app_name"></a> [codedeploy\_app\_name](#output\_codedeploy\_app\_name) | n/a |
| <a name="output_codedeploy_deployment_group_arn"></a> [codedeploy\_deployment\_group\_arn](#output\_codedeploy\_deployment\_group\_arn) | n/a |
| <a name="output_codedeploy_deployment_group_name"></a> [codedeploy\_deployment\_group\_name](#output\_codedeploy\_deployment\_group\_name) | n/a |
<!-- END_TF_DOCS -->