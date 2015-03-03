    typedef struct serialPort {
    
        const struct serialPortVTable *vTable;
    
        portMode_t mode;
        uint32_t baudRate;

        uint32_t rxBufferSize;
        uint32_t txBufferSize;
        volatile uint8_t *rxBuffer;
        volatile uint8_t *txBuffer;
        uint32_t rxBufferHead;
        uint32_t rxBufferTail;
        uint32_t txBufferHead;
        uint32_t txBufferTail;

        // FIXME rename member to rxCallback
        serialReceiveCallbackPtr callback;
    } serialPort_t;