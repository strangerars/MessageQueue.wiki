*MessageQueue*
Класс, реализует блокирующую очередь с приоритетами, для асинхронного обмена сообщениями между несколькими потоками «писателей» и «читателей».
Класс MessageQueue поддерживает механизм HWM/LWM (high water mark/low water mark), приоритеты сообщений, и блокирующий вызов get (вызов блокируется, до появления сообщения в очереди).



*Публичные методы класса*

***

* (Constructor)
* (Destructor)
* get
* put
* start
* stop
* set_events


*Частные методы класса*

***
* hwl_check
* lwm_check
* notify_lwm
* notify_hwm
* notify_start
* notify_stop



*Частные члены класса*

***
* m_queue_size
* m_hwm
* m_lwm
* m_shedding_is_on
* m_is_started
* m_queue_ptr
* m_mutex
* m_non_empty_cond
* m_handlers
