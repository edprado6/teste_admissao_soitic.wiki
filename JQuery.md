/*
 * Formata Microsoft Json Date em uma data no formato dd/mm/yyyy.
 */
`function fomateDate(dataAFormatar) {`
    `var dataRetornada = new Date(parseInt(dataAFormatar.substr(6)));`
    `dataRetornada = dataRetornada.getDate() + "/" + dataRetornada.getMonth() + 1 + "/" + dataRetornada.getFullYear();`
    `return dataRetornada;`
`}`