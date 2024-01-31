# Module: alb 

## Resources

| Name | Type |
|------|------|
| [aws_lb.load_balancer](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb) | resource |
| [aws_security_group.allow_from_lb](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group) | resource |
| [aws_security_group.allow_internet](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_load_balancer_name"></a> [load\_balancer\_name](#input\_load\_balancer\_name) | n/a | `string` | n/a | yes |
| <a name="input_security_group_from_internet_name"></a> [security\_group\_from\_internet\_name](#input\_security\_group\_from\_internet\_name) | n/a | `string` | n/a | yes |
| <a name="input_security_group_from_lb_name"></a> [security\_group\_from\_lb\_name](#input\_security\_group\_from\_lb\_name) | n/a | `string` | n/a | yes |
| <a name="input_subnet_ids"></a> [subnet\_ids](#input\_subnet\_ids) | n/a | `list(string)` | n/a | yes |
| <a name="input_vpc_id"></a> [vpc\_id](#input\_vpc\_id) | n/a | `string` | n/a | yes |
| <a name="input_load_balancer_internal"></a> [load\_balancer\_internal](#input\_load\_balancer\_internal) | n/a | `bool` | `false` | no |
| <a name="input_security_group_from_internet_allowed_tcp_ports"></a> [security\_group\_from\_internet\_allowed\_tcp\_ports](#input\_security\_group\_from\_internet\_allowed\_tcp\_ports) | n/a | `list(number)` | <pre>[<br>  80,<br>  443<br>]</pre> | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_arn"></a> [arn](#output\_arn) | n/a |
| <a name="output_dns_name"></a> [dns\_name](#output\_dns\_name) | n/a |
| <a name="output_security_group_from_internet_id"></a> [security\_group\_from\_internet\_id](#output\_security\_group\_from\_internet\_id) | n/a |
| <a name="output_security_group_from_lb_id"></a> [security\_group\_from\_lb\_id](#output\_security\_group\_from\_lb\_id) | n/a |
| <a name="output_subnet_ids"></a> [subnet\_ids](#output\_subnet\_ids) | n/a |
| <a name="output_vpc_id"></a> [vpc\_id](#output\_vpc\_id) | n/a |
| <a name="output_zone_id"></a> [zone\_id](#output\_zone\_id) | n/a |