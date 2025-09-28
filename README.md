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
