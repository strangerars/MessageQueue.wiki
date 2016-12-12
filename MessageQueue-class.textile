class MessageQueue
{
public:
	RetCodes get(T& item);
	RetCodes put(T&& item, int priority);
	void start();
	void stop();
	void set_events(IMessageQueueEvents* subscriber);
	MessageQueue(int queue_size, int hwm, int lwm);
	MessageQueue(const MessageQueue&) = delete;
	MessageQueue(MessageQueue&&) = delete;
	~MessageQueue();

private:
	using P = pair<T, int>;
	struct Compare {
		bool operator()(P const & p1, P const & p2);
	};
	bool hwl_check();
	bool lwm_check();
	void notify_lwm();
	void notify_hwm();
	void notify_start();
	void notify_stop();
	int m_queue_size;
	int m_hwm;
	int m_lwm;
	bool m_shedding_is_on = false;
	bool m_is_started = false;
	unique_ptr<std::priority_queue < P, vector<P>, Compare>> m_queue_ptr;
	std::mutex m_mutex;
	std::condition_variable m_non_empty_cond;
	typedef std::map<int, IMessageQueueEvents*> HandlersMap;
	HandlersMap m_handlers;
	int m_handlers_id = 0;
};