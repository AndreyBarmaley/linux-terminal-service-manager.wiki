1. собирать с флагом **-DCMAKE_BUILD_TYPE=Release**
2. отключить debug логи:  
  - "**logging:level**": установить **error** или **info**  
  - "**encoding:debug**": установить **0**  
3. использовать "**encoding:threads**" больше **1**  
4. использовать **pixel format** одинаковый и для клиента и для сервера
4. переключить VNC клиента на режим кодирования TRLE  
