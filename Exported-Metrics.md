This page is currently out-of-date for version 0.9.3

Metric  | Type  | Help
------- |------ |------
cassandra_buffer_pool_misses_total | Counter | Total number of requests to the BufferPool requiring allocation of a new ByteBuffer.
cassandra_buffer_pool_size_bytes | Gauge | Current size in bytes of the global BufferPool.
cassandra_cache_capacity_bytes | Gauge | Not available
cassandra_cache_entries | Gauge | Not available
cassandra_cache_estimated_size_bytes | Gauge | Not available
cassandra_cache_hits_total | Counter | Not available
cassandra_cache_miss_latency_seconds | Summary | Not available
cassandra_cache_requests_total | Counter | Not available
cassandra_client_authentication_failures_total | Counter | Total number of failed client authentication requests.
cassandra_client_authentication_successes_total | Counter | Total number of successful client authentication requests.
cassandra_client_native_connections | Gauge | Current number of CQL connections.
cassandra_client_request_failures_total | Counter | Total number of failed requests.
cassandra_client_request_latency_seconds | Summary | Request latency.
cassandra_client_request_timeouts_total | Counter | Total number of timeouts encountered (since server start).
cassandra_client_request_unavailable_exceptions_total | Counter | Total number of UnavailableExceptions thrown.
cassandra_commit_log_commit_latency_seconds | Summary | Not available
cassandra_commit_log_completed_tasks_total | Counter | Total number of commit log messages written (since server start).
cassandra_commit_log_pending_tasks | Gauge | Number of commit log messages written not yet fsyncâ€™d.
cassandra_commit_log_segment_allocation_latency_seconds | Summary | Not available
cassandra_commit_log_size_bytes | Gauge | Current size used by all commit log segments.
cassandra_compaction_bytes_compacted_total | Counter | Total number of bytes compacted (since server start).
cassandra_compaction_completed_tasks_total | Counter | Total number of completed compaction tasks (since server start).
cassandra_compaction_completed_total | Counter | Total number of compactions (since server start).
cassandra_compaction_pending_tasks | Gauge | Estimated number of compactions remaining.
cassandra_cql_prepared_statements | Gauge | The current number of CQL and Thrift prepared statements in the statement cache.
cassandra_cql_prepared_statements_evicted_total | Counter | Total number of CQL and Thrift prepared statements evicted from the statement cache.
cassandra_cql_statements_executed_total | Counter | Total number of CQL statements executed.
cassandra_dropped_messages_cross_node_latency_seconds | Summary | Not available
cassandra_dropped_messages_internal_latency_seconds | Summary | Not available
cassandra_dropped_messages_total | Counter | Not available
cassandra_endpoint_connection_completed_tasks_total | Counter | Not available
cassandra_endpoint_connection_dropped_tasks_total | Counter | Not available
cassandra_endpoint_connection_pending_tasks | Gauge | Not available
cassandra_endpoint_connection_timeouts_total | Counter | Not available
cassandra_endpoint_downtime_seconds | Gauge | Not available
cassandra_endpoint_generation | Gauge | Current endpoint generation number.
cassandra_endpoint_phi | Gauge | Not available
cassandra_endpoints | Gauge | Not available
cassandra_memtable_pool_allocation_latency_seconds | Summary| Not available
cassandra_messaging_cross_node_latency_seconds | Summary | Not available
cassandra_storage_exceptions_total | Counter | Not available
cassandra_storage_hints_in_progress | Counter | Not available
cassandra_storage_hints_total | Counter | Not available
cassandra_storage_load_bytes | Gauge | Not available
cassandra_table_bloom_filter_disk_space_used_bytes | Gauge | Not available
cassandra_table_bloom_filter_false_positives_total | Counter| Not available
cassandra_table_bloom_filter_false_ratio | Gauge | Not available
cassandra_table_column_update_time_delta_seconds | Summary | Not available
cassandra_table_compaction_bytes_written_total | Counter | Not available
cassandra_table_compression_metadata_offheap_bytes | Gauge | Not available
cassandra_table_compression_ratio | Gauge | Not available
cassandra_table_coordinator_latency_seconds | Summary | Not available
cassandra_table_disk_space_bytes | Gauge | Not available
cassandra_table_dropped_mutations_total | Counter | Not available
cassandra_table_estimated_columns | Summary | Not available
cassandra_table_estimated_partition_size_bytes | Summary | Not available
cassandra_table_estimated_partitions | Gauge | Not available
cassandra_table_estimated_pending_compactions | Gauge | Not available
cassandra_table_flushed_bytes_total | Counter | Not available
cassandra_table_free_memtable_latency_seconds | Summary | Not available
cassandra_table_key_cache_hit_ratio | Gauge | Not available
cassandra_table_live_disk_space_bytes | Gauge | Not available
cassandra_table_live_rows_scanned | Summary | Not available
cassandra_table_live_sstables | Gauge | Not available
cassandra_table_memory_used_bytes | Gauge | Not available
cassandra_table_memtable_columns | Gauge | Not available
cassandra_table_memtable_live_bytes | Gauge | Not available
cassandra_table_memtable_switches | Counter | Not available
cassandra_table_operation_latency_seconds | Summary | Not available
cassandra_table_partition_size_maximum_bytes | Gauge | Not available
cassandra_table_partition_size_mean_bytes | Gauge | Not available
cassandra_table_partition_size_minimum_bytes | Gauge | Not available
cassandra_table_pending_flushes | Gauge | Not available
cassandra_table_repaired_percent | Gauge | Not available
cassandra_table_row_cache_hits | Gauge | Not available
cassandra_table_row_cache_misses | Gauge | Not available
cassandra_table_speculative_retries_total | Counter | Not available
cassandra_table_sstables_per_read | Summary | Not available
cassandra_table_tombstones_scanned | Summary | Not available
cassandra_table_view_lock_acquisition_seconds | Summary | Not available
cassandra_table_view_read_seconds | Summary | Not available
cassandra_thread_pool_active_tasks | Gauge | Not available
cassandra_thread_pool_blocked_tasks | Gauge | Not available
cassandra_thread_pool_blocked_tasks_total | Counter | Not available
cassandra_thread_pool_completed_tasks_total | Counter | Not available
cassandra_thread_pool_maximum_tasks | Gauge                 | Not available