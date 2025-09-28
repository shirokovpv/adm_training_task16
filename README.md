# adm_training_task16
<h1 align="center">Занятие 16. PAM</h1>
<h3 class="western"><a name="_heading=h.h6i87lkp3f19"></a> <span style="font-family: Roboto, serif;"><span style="font-size: small;">Описание домашнего задания</span></span></h3>
<p><span style="font-weight: 300;">Ограничить доступ к системе для всех пользователей, кроме группы администраторов, в выходные дни (суббота и воскресенье), за исключением праздничных дней.</span></p>
<h3 class="western"><a name="_heading=h.df570rpzx1qg"></a><span style="font-family: Roboto, serif;"><span style="font-size: small;">Используемые ОС</span></span></h3>
<p style="line-height: 108%; margin-bottom: 0.28cm;" align="justify"><span style="font-family: Roboto, serif;">Хостовая ОС Ubuntu 24.04 Desktop с установленным Vagrant 2.3.5. VirtualBox версия 7.0.16_Ubuntu r162802</span></span></p>
<h3 class="western"><span style="font-family: Roboto, serif;"><span style="font-size: small;">Выполнение</span></span></h3>
<p>******************************</p>
<p>Ввиду невозможности в нынешних реалиях воспользоваться стандартными репозиториями Vagrant (в РФ они сейчас не доступны), предложено обходное решение. Использован репозиторий, развернутый на&nbsp;<a href="https://vagrant.elab.pro/" rel="nofollow">https://vagrant.elab.pro/</a></p>
<p>Так как официальный пакет последней версии Vagrant также не доступен для скачивания, пакет взят оттуда же. Версия 2.3.5.</p>
<img width="411" height="88" alt="image" src="https://github.com/user-attachments/assets/7591c684-f543-4bf6-bfa8-3706a7648c97" />
<p>&nbsp;</p>
<p>Для подключения репозитория надо добавить в Vagrant-файл строку:</p>
<p><code>ENV['VAGRANT_SERVER_URL'] = 'https://vagrant.elab.pro'</code></p>
<p>И изменить box_name и box_version (как в репозитории, если туда зайти).</p>
<img width="241" height="398" alt="image" src="https://github.com/user-attachments/assets/29392a6d-35a5-472e-96d9-445e10f1a9c5" />
<p>******************************</p>
<p><span style="font-weight: 400;">Создадим каталог task16, а в нем Vagrantfile (взятый из методички и измененный в соответствии с нашим обходным решением), в котором будут указаны параметры нашей ВМ. Измененный Vagrant-файл прикладываю сюда.</span></p>
<img width="810" height="801" alt="image" src="https://github.com/user-attachments/assets/adcd8cec-5c29-4e89-884a-e2c884632662" />
<p>&nbsp;</p>
<p><span style="font-weight: 300;">После создания Vagrantfile запустим нашу ВМ командой <code>vagrant up</code>. Будет создана одна виртуальная машина.</span></p>
<img width="823" height="952" alt="image" src="https://github.com/user-attachments/assets/767d094c-1734-44b9-964f-d2794e588955" />
<p>&nbsp;</p>
<p><span style="font-weight: 300;">В VirtualBox видим, что ВМ установлена и запущена:</span></p>
<img width="1098" height="570" alt="image" src="https://github.com/user-attachments/assets/3f060d7e-8005-42be-83f2-07e38c9deaa5" />
<p>&nbsp;</p>
<p><strong>Настройка запрета для всех пользователей (кроме группы Admin) логина в выходные дни (Праздники не учитываются)</strong></p>
<ol>
<li><span style="font-weight: 300;"> Подключаемся к нашей созданной ВМ: </span><span style="font-weight: 300;"><code>vagrant ssh</code></span></li>
</ol>
<img width="736" height="691" alt="image" src="https://github.com/user-attachments/assets/6a0cbe41-5fc9-4e03-861c-a12ce96546d7" />
<p>&nbsp;</p>
<ol start="2">
<li><span style="font-weight: 300;"> Переходим в root-пользователя: </span><span style="font-weight: 300;"><code>sudo -i</code></span></li>
</ol>
<img width="241" height="52" alt="image" src="https://github.com/user-attachments/assets/8093f842-085c-4ecf-ba32-c0e9f53ba7d0" />
<p>&nbsp;</p>
<ol start="3">
<li><span style="font-weight: 300;">Создаём пользователя otusadm и otus: </span><span style="font-weight: 300;"><code>sudo adduser otusadm && sudo adduser otus</code></span>
<p><em><span style="font-weight: 300;">Для примера мы указываем одинаковые пароли "Otus2025!" для пользователя otus и otusadm</span></em></p>
</li>
</ol>
<img width="615" height="750" alt="image" src="https://github.com/user-attachments/assets/3619c6b3-9582-4cf7-866d-93513d834b21" />
<p>&nbsp;</p>
<ol start="4">
<li>
<span style="font-weight: 300;">Создаём группу admin: </span><span style="font-weight: 300;"><code>sudo groupadd -f admin</code></span></li>
</ol>
<img width="389" height="55" alt="image" src="https://github.com/user-attachments/assets/6c956bce-0280-428b-a889-6cc9a1a4ae7e" />
<p>&nbsp;</p>
<ol start="5">
<li>
<p><span style="font-weight: 300;">Добавляем пользователей vagrant, root и otusadm в группу admin:</span></p>
<p><span style="font-weight: 300;"><code>usermod otusadm -a -G admin &amp;&amp; usermod root -a -G admin &amp;&amp; usermod vagrant -a -G admin</code></span></p>
</li>
</ol>
<img width="808" height="72" alt="image" src="https://github.com/user-attachments/assets/c652b090-8c2d-49a6-b6ef-23ec69dd071b" />
<p>&nbsp;</p>
<p><span style="font-weight: 300;">После создания пользователей, нужно проверить, что они могут подключаться по SSH к нашей ВМ. Для этого в отдельном терминале пытаемся подключиться с хостовой машины:&nbsp;</span></p>
<p><span style="font-weight: 300;"><code>ssh otus@192.168.57.10</code></span></p>
<p><span style="font-weight: 300;">Далее вводим наш созданный пароль. Затем проверяем, что это действительно пользователь otus, командой <code>whoami</code></code>&nbsp;</span></p>
<img width="755" height="910" alt="image" src="https://github.com/user-attachments/assets/0ed2b461-330d-494b-bc77-f3e712a77079" />
<p>&nbsp;</p>
<p><span style="font-weight: 300;">Далее настроим правило, по которому все пользователи кроме тех, что указаны в группе admin не смогут подключаться в выходные дни:</span></p>
<ol start="6">
<li><span style="font-weight: 300;"> Проверим, что пользователи root, vagrant и otusadm есть в группе admin:</span>
<p><code>cat /etc/group | grep admin</code></p>
</li>
</ol>
<img width="404" height="76" alt="image" src="https://github.com/user-attachments/assets/dc639b0a-5fce-4b21-a402-77a4e7027295" />
<p>&nbsp;</p>
<p><span style="font-weight: 300;">Выберем метод PAM-аутентификации, так как у нас используется только ограничение по времени, то было бы логично использовать метод pam_time, однако, данный метод не работает с локальными группами пользователей, и, получается, что использование данного метода добавит нам большое количество однообразных строк с разными пользователями. В текущей ситуации лучше написать небольшой скрипт контроля и использовать модуль pam_exec</span></p>
<ol start="7">
<li><span style="font-weight: 300;"> Создадим файл-скрипт /usr/local/bin/login.sh</span>
<p><span style="font-weight: 300;"><code>nano /usr/local/bin/login.sh</code></span></p>
<p><em><span style="font-weight: 300;">В скрипте подписаны все условия. Скрипт работает по принципу:&nbsp;</span></em></p>
<p><em><span style="font-weight: 300;">Если сегодня суббота или воскресенье, то нужно проверить, входит ли пользователь в группу admin, если не входит &mdash; то подключение запрещено. При любых других вариантах подключение разрешено.&nbsp;</span></em></p>
</li>
</ol>
<code>
<p>#!/bin/bash</p>
<p>#Первое условие: если день недели суббота или воскресенье</p>
<p>if&nbsp;[ $(date&nbsp;+%a) = "Sat" ]&nbsp;||&nbsp;[&nbsp;$(date&nbsp;+%a) = "Sun" ]; then</p>
<p>&nbsp;#Второе условие: входит ли пользователь в группу admin</p>
<p>&nbsp;if&nbsp;getent group admin&nbsp;|&nbsp;grep&nbsp;-qw "$PAM_USER"; then</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#Если пользователь входит в группу admin, то он может подключиться</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;exit&nbsp;0</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;else</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#Иначе ошибка (не сможет подключиться)</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;exit&nbsp;1</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;fi</p>
<p>&nbsp;&nbsp;#Если день не выходной, то подключиться может любой пользователь</p>
<p>&nbsp;&nbsp;else</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;exit&nbsp;0</p>
<p>fi</p>
</code>
<img width="768" height="383" alt="image" src="https://github.com/user-attachments/assets/dee1e80d-c028-4ea4-b651-038e4664b829" />
<p>&nbsp;</p>
<ol start="8">
<li><span style="font-weight: 300;"> Добавим права на исполнение файла: </span><span style="font-weight: 300;"><code>chmod +x /usr/local/bin/login.sh</code></span>
</li>
</ol>
<img width="459" height="50" alt="image" src="https://github.com/user-attachments/assets/d4caa87b-b23a-4fd9-8ba0-cd90e18ae4c6" />
<p>&nbsp;</p>
<ol start="9">
<li><span style="font-weight: 300;"> Укажем в файле /etc/pam.d/sshd модуль pam_exec и наш скрипт:</span>
<p>&nbsp;<span style="font-weight: 300;"><code>nano /etc/pam.d/sshd</code></span></p>
  <p>&nbsp;<span style="font-weight: 300;">Добавим строку:</span></p>
  <p>&nbsp;<span style="font-weight: 300;"><code>auth required pam_exec.so debug /usr/local/bin/login.sh</code></span></p>
</li>
</ol>
<img width="745" height="325" alt="image" src="https://github.com/user-attachments/assets/6d490e9a-2a6c-4da4-b8f2-d1af1f738f5d" />
<p>&nbsp;</p>
<p><span style="font-weight: 300;">На этом настройка завершена, нужно только проверить, что скрипт отрабатывает корректно. Сегодня воскресенье, 28 сентября. Попробуем подключиться под пользователями к ВМ:</span></p>
<img width="745" height="933" alt="image" src="https://github.com/user-attachments/assets/39b3eba8-3d9a-4657-9901-9c3d5fa6b456" />
<p>&nbsp;</p>
<p><span style="font-weight: 300;">Видим, что при подключении пользователя otus появляется ошибка "permission denied", тогда как пользователь otusadm подключается нормально. Условия отрабатывают.</span></p>
<p><span style="font-weight: 300;">Сменим дату на пятницу и попробуем еще раз:</span></p>
<img width="607" height="169" alt="image" src="https://github.com/user-attachments/assets/b4be2330-ea59-4f61-ab7a-f25df5c75e10" />
<img width="961" height="996" alt="image" src="https://github.com/user-attachments/assets/6a285656-60ed-48ff-8724-459aeec5c58b" />
<p>&nbsp;</p>
<p><span style="font-weight: 300;">В пятницу подключаются оба пользователя. Задание завершено.</span></p>
