```Xml
{
	status: 0,
	info: "success",
	request: {
		ac: "getInstanceInfo",
		instance: "face_attr"
	},
	duration: "0ms",
	response: {
		datas: {
			computer: {
				flow_state: {
					historyProcess: {     //历史处理数据量统计
						1652803200: 729
					},
					performance: -1,     //实时统计最高性能
					currentTimeProcess: 729,    //当天处理数据量统计
					failProcess: 0,      //历史总共处理失败数据量统计
					totalProcess: 729,  //历史总共处理数据量统计
					flowStartTime: 1652842876, //流任务开始时间
					blockTime: 0,  //流批次计算累计阻塞次数
					realBlockTime: 0,  //流批次计算实时阻塞次数
					avgload: -1  //实时负载统计
				}
			},
			searcher: {
				pool_status_(default_is_writer): "Active Connections:1,Free Connections:0,Max Connection:5"
			},
			task: {
				full_thread_status: {
					MAIN: "Ready"
				},
				breaker_is_on: false,      //断路器是否打开
				current_fail_freq: 2147483647,     //当前流故障频率（second)，该值表示无限大
				valve_turn_level: 9,        //当前任务的优先级
				full_storage_status: {},  //全量状态
				incremental_progress: "none",  //增量处理过程状态数据
				incremental_thread_status: {
					MAIN: "Ready"
				},
				full_progress: {
					full: "none"    //全量处理过程状态数据
				},
				total_fail_times: 0,   //历史总共故障次数
				incremental_storage_status: {  //增量状态
					.: "1652842885"
				}
			},
			node_info: {
				node_ip: "192.168.11.11",
				pipe_size: 10000,
				node_id: 2,
				status: "online"
			},
			reader: {
				flow_state: {
					historyProcess: {
						1652803200: 729
					},
					performance: -1,
					currentTimeProcess: 729,
					failProcess: 0,
					totalProcess: 729,
					flowStartTime: 1652842876,
					blockTime: 0,  //流批次计算累计阻塞次数
					realBlockTime: 0,  //流批次计算实时阻塞次数
					avgload: -1
				},
				pool_status: {: "Active Connections:1,Free Connections:0,Max Connection:5"
				}
			},
			writer: {
				flow_state: {
					historyProcess: {
						1652803200: 4
					},
					performance: -1,
					currentTimeProcess: 4,
					failProcess: 0,
					totalProcess: 4,
					flowStartTime: 1652842876,
					blockTime: 0,  //流批次计算累计阻塞次数
					realBlockTime: 0,  //流批次计算实时阻塞次数
					avgload: -1
				},
				pool_status: {: "Active Connections:1,Free Connections:0,Max Connection:5"
				}
			}
		}
	},
	createTime: "2022-05-18 13:31:18",
	__SOURCE: "ElasticFlow",
	__VERSION: "5.4.1",
	__NODEID: 3,
	__DISTRIBUTE_RUN: true,
	__NODETYPE: "master",
	__ENV: "beta",
	__IS_DEBUG: false,
	__SYS_START_TIME: "2022-05-18 13:27:40"
}
```