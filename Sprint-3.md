<h1 style="text-align: center;"> Botflow </h1>
<h2 style="text-align: center;"> SPRINT 3 - (11/03/2021 - 25/03/2021)</h2>

## Divisão de issues

| Número da Issue | Descrição | Responsáveis |
| -------- | -------- | -------- |
| #142 | Exported files are invalid | Kalebe Lopes |
| #144 | Remove empty balloons when inserting/editing utters | Francisco Heronildo |
| #148 | Review README info | Lude Ribeiro |
| #152 | Handle API errors on the frontend | Miguel Alves | 
| #171 | Create Unit tests for backend | Amanda Muniz e Letícia Karla Araújo |
| #12 | Support localization | Gabriel Filipe Manso |
| #48 | Document API endpoit usage | Gabriel Filipe Manso |
| #168 | Create CI (back-end) | Gabriel Filipe Manso |


## Issues Mantidas - Sprint 3
| Número da Issue | Descrição | Motivo de ser mantida | Responsável
| -------- | -------- | -------- | -------- |
| #152 | Handle API errors on the frontend | Esta issue se revelou uma surpresa por conta da complexidade e tamanho dos processos requeridos. Ela não se trata somente do trato e apresentação dos erros ao usuário, mas possui tasks que indicam a necessidade de uma reflexão sobre o estado atual de funcionamento do software e quais mudanças poderiam ocorrer para evitar erros. Além disso, indica que outras issues podem ser geradas para implementar tais mudanças. E só então, após isso, devemos tratar e apresentar os erros ao usuário através do front-end da aplicação. Um documento foi gerado contendo todos os erros lançados pela API (que competem ao usuário) e indicando o que os ocasiona (Tabela Anexo1)  | Miguel Alves e Lude |

## Dívidas Técnicas - Sprint 2  -> Sprint 3

| Número da Issue | Descrição | Responsáveis |
| -------- | -------- | -------- |
| #152 | Handle API errors on the frontend | Miguel Alves | 
| #170 | Create CI (front-end) | Gabriel Filipe Manso |
| #148 | Review README info | Lude Ribeiro |
| #142 | Exported files are invalid | Kalebe Lopes |
| #144 | Remove empty balloons when inserting/editing utters | Francisco Heronildo |
| #171 | Create Unit tests for backend | Amanda Muniz e Letícia Karla Araújo |

## Dívidas Técnicas - Sprint 3 -> Sprint 4

| Número da Issue | Descrição | Responsáveis |
| -------- | -------- | -------- |
| #48 | Document API endpoit usage | Gabriel Filipe Manso   |
| #168| (WIP) CI workflow (back-end) | Gabriel Filipe Manso |
| #12 | (WIP) Support localization | Gabriel Filipe Manso   |
| #142 | Exported files are invalid | Kalebe Lopes |
| #144 | Remove empty balloons when inserting/editing utters | Francisco Heronildo |


## PRs Abertos - Sprint 3

| Número da Issue | Descrição | Número do PR | Responsáveis |
| -------- | -------- | -------- | -------- |
| #171 | Create Unit tests backend | #30 |Amanda Muniz e Letícia Karla Araújo |
| #169 |FIX Changing Dockerfile to fix django import | #26 | Amanda Muniz |
| #149 | Remove all LAPPIS and TAIS info from code | #25 | Gabriel Filipe Manso |
| #170 | CI workflow (front-end) | #166 | Gabriel Filipe Manso |
| #168 | (WIP) CI workflow (back-end) | #27 | Gabriel Filipe Manso |
| #12 | (WIP) Support localization | #173 | Gabriel Filipe Manso |
| #148 | Review README info | #172 | Lude Ribeiro |



## Tabela Anexo 1
<p align="center">&nbsp;</p>
<table border="1" width="643" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td width="103">
<p align="center"><strong>Endpoint</strong></p>
</td>
<td width="116">
<p align="center"><strong>Method</strong></p>
</td>
<td width="116">
<p align="center"><strong>Response Status Code</strong></p>
</td>
<td width="154">
<p align="center"><strong>Error message</strong></p>
</td>
<td width="154">
<p align="center"><strong>Error cause</strong></p>
</td>
</tr>
<tr>
<td rowspan="14" width="103">
<p align="center">/intents</p>
</td>
<td rowspan="2" width="116">
<p align="center">GET</p>
</td>
<td width="116">
<p align="center">200</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request / The page is unvaliable</p>
</td>
</tr>
<tr>
<td rowspan="5" width="116">
<p align="center">POST</p>
</td>
<td width="116">
<p align="center">201</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td rowspan="3" width="116">
<p align="center">400</p>
</td>
<td width="154">
<p align="center">&lsquo;Missing keys&rsquo;</p>
</td>
<td width="154">
<p align="center">There is a key missing or both of them.</p>
<p align="center">&lsquo;name&rsquo; or &lsquo;samples&rsquo;</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;Name should contain no special characters other than underscore&rsquo;</p>
</td>
<td width="154">
<p align="center">The user added a invalid character to the &lsquo;name&rsquo;</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;There should be at least one sample&rsquo;</p>
</td>
<td width="154">
<p align="center">There are no valid samples provided</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request/ The page is unvaliable</p>
</td>
</tr>
<tr>
<td rowspan="2" width="116">
<p align="center">DELETE</p>
</td>
<td width="116">
<p align="center">204</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request/ The page is unvaliable</p>
</td>
</tr>
<tr>
<td rowspan="5" width="116">
<p align="center">PUT</p>
</td>
<td width="116">
<p align="center">200</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td rowspan="3" width="116">
<p align="center">400</p>
</td>
<td width="154">
<p align="center">&lsquo;Missing keys&rsquo;</p>
</td>
<td width="154">
<p align="center">There is a key missing or both of them.</p>
<p align="center">&lsquo;name&rsquo; or &lsquo;samples&rsquo;</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;Name should contain no special characters other than underscore&rsquo;</p>
</td>
<td width="154">
<p align="center">The user added a invalid character to the &lsquo;name&rsquo;</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;There should be at least one sample&rsquo;</p>
</td>
<td width="154">
<p align="center">There are no valid samples provided</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request/ The page is unvaliable</p>
</td>
</tr>
</tbody>
</table>
<p align="center">&nbsp;</p>
<p align="center">&nbsp;</p>
<table border="1" width="643" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td width="103" height="21">
<p align="center"><strong>Endpoint</strong></p>
</td>
<td width="116">
<p align="center"><strong>Method</strong></p>
</td>
<td width="116">
<p align="center"><strong>Response Status Code</strong></p>
</td>
<td width="154">
<p align="center"><strong>Error message</strong></p>
</td>
<td width="154">
<p align="center"><strong>Error cause</strong></p>
</td>
</tr>
<tr>
<td rowspan="16" width="103" height="21">
<p align="center">/utters</p>
</td>
<td rowspan="2" width="116">
<p align="center">GET</p>
</td>
<td width="116">
<p align="center">200</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request / The page is unvaliable</p>
</td>
</tr>
<tr>
<td rowspan="6" width="116">
<p align="center">POST</p>
</td>
<td width="116">
<p align="center">201</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td rowspan="4" width="116">
<p align="center">400</p>
</td>
<td width="154">
<p align="center">&lsquo;Missing keys&rsquo;</p>
</td>
<td width="154">
<p align="center">At least one of &lsquo;name&rsquo;, &lsquo;multiple_alternatives&rsquo; or &lsquo;alternatives&rsquo; is not provided</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;Name should contain no special characters other than underscore&rsquo;</p>
</td>
<td width="154">
<p align="center">The user added a invalid character to the &lsquo;name&rsquo;</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;Multiple alternatives field should be a boolean&rsquo;</p>
</td>
<td width="154">
<p align="center">This error has a strange way to happen. It considers that the &lsquo;multiple_alternatives&rsquo; parameter is not a boolean. But, through normal usage of the app, this is not possible. This error helps to protect the app of breaking through bad intentional usage of its endpoints.</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;Invalid alternatives&rsquo;</p>
</td>
<td width="154">
<p align="center">No utter content was provided</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request / The page is unvaliable</p>
</td>
</tr>
<tr>
<td rowspan="2" width="116">
<p align="center">DELETE</p>
</td>
<td width="116">
<p align="center">204</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request / The page is unvaliable</p>
</td>
</tr>
<tr>
<td rowspan="6" width="116">
<p align="center">PUT</p>
</td>
<td width="116">
<p align="center">200</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td rowspan="4" width="116">
<p align="center">400</p>
</td>
<td width="154">
<p align="center">&lsquo;Missing keys&rsquo;</p>
</td>
<td width="154">
<p align="center">At least one of &lsquo;name&rsquo;, &lsquo;multiple_alternatives&rsquo; or &lsquo;alternatives&rsquo; is not provided</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;Name should contain no special characters other than underscore&rsquo;</p>
</td>
<td width="154">
<p align="center">The user added a invalid character to the &lsquo;name&rsquo;</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;Multiple alternatives field should be a boolean&rsquo;</p>
</td>
<td width="154">
<p align="center">This error has a strange way to happen. It considers that the &lsquo;multiple_alternatives&rsquo; parameter is not a boolean. But, through normal usage of the app, this is not possible. This error helps to protect the app of breaking through bad intentional usage of its endpoints.</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;Invalid alternatives&rsquo;</p>
</td>
<td width="154">
<p align="center">No utter content was provided</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request / The page is unvaliable</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<table border="1" width="643" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td width="103" height="21">
<p align="center"><strong>Endpoint</strong></p>
</td>
<td width="116">
<p align="center"><strong>Method</strong></p>
</td>
<td width="116">
<p align="center"><strong>Response Status Code</strong></p>
</td>
<td width="154">
<p align="center"><strong>Error message</strong></p>
</td>
<td width="154">
<p align="center"><strong>Error cause</strong></p>
</td>
</tr>
<tr>
<td rowspan="12" width="103" height="21">
<p align="center">/stories</p>
</td>
<td rowspan="2" width="116">
<p align="center">GET</p>
</td>
<td width="116">
<p align="center">200</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request / The page is unvaliable</p>
</td>
</tr>
<tr>
<td rowspan="4" width="116">
<p align="center">POST</p>
</td>
<td width="116">
<p align="center">201</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td rowspan="2" width="116">
<p align="center">400</p>
</td>
<td width="154">
<p align="center">&lsquo;Invalid data&rsquo;</p>
</td>
<td width="154">
<p align="center">No stories content was provided</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;Invalid content array&rsquo;</p>
</td>
<td width="154">
<p align="center">The content provided doesnt have the correct form</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request / The page is unvaliable</p>
</td>
</tr>
<tr>
<td rowspan="2" width="116">
<p align="center">DELETE</p>
</td>
<td width="116">
<p align="center">204</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request / The page is unvaliable</p>
</td>
</tr>
<tr>
<td rowspan="4" width="116">
<p align="center">PUT</p>
</td>
<td width="116">
<p align="center">200</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Not an error</p>
</td>
</tr>
<tr>
<td rowspan="2" width="116">
<p align="center">400</p>
</td>
<td width="154">
<p align="center">&lsquo;Invalid data&rsquo;</p>
</td>
<td width="154">
<p align="center">No stories content was provided</p>
</td>
</tr>
<tr>
<td width="154">
<p align="center">&lsquo;Invalid content array&rsquo;</p>
</td>
<td width="154">
<p align="center">The content provided doesnt have the correct form</p>
</td>
</tr>
<tr>
<td width="116">
<p align="center">404</p>
</td>
<td width="154">
<p align="center">-</p>
</td>
<td width="154">
<p align="center">Could not found the object of the request / The page is unvaliable</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
