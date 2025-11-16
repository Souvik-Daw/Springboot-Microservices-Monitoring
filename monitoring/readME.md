http_server_requests_seconds_count
sum(rate(http_server_requests_seconds_count[1m]))
sum by (uri) (rate(http_server_requests_seconds_count[1m]))
sum(rate(http_server_requests_seconds_count{status!~"2.."}[1m]))
sum by (status) (rate(http_server_requests_seconds_count[1m]))
process_cpu_usage
system_cpu_usage
jvm_memory_used_bytes
application_ready_time_seconds
