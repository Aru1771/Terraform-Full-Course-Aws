check blocks:
--------------

A Terraform check block validates a condition and reports a warning if the condition fails. Unlike a failed precondition or postcondition, it does not block the infrastructure operation.

2. Syntax

        check "ec2_running_status" {
          assert {
            condition     = aws_instance.app.instance_state == "running"
            error_message = "Empower EC2 instance is not running."
          }
        }


Understand the references:

    - check "ec2_running_status" — name of the validation block.
    - assert — defines the assertion.
    - aws_instance.app.instance_state — actual EC2 instance state.
    - "running" — expected state.
    - error_message — warning message when the assertion fails.


<img width="1086" height="417" alt="image" src="https://github.com/user-attachments/assets/f8578193-f8ed-4442-9ef4-abf600f0a2b2" />

<img width="981" height="572" alt="image" src="https://github.com/user-attachments/assets/1c6fff02-02f7-4163-8c35-9804bef4fb96" />

    check "ec2_health_check" {
      assert {
        condition = alltrue([
          for instances in aws_instance.application:
            instances.instance_state == "running"
        ])
    
        error_message = "One or more EC2 instances are not in running state."
    
      }
    }
    
we have to write this check block outside of the resource block in main.tf file.

# Alltrue(list) - is a terraform function returns true if all elements in a given collection are true or "true". It also returns true if the collection is empty.




